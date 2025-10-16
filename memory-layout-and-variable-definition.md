<html><head></head><body><p>Excellent — let’s unpack your <strong><code>ram.asm</code></strong> file step by step.<br>
It’s a <strong>memory layout and variable definition</strong> file for your TEC-1 (Z80-based) MINT or Forth-style interpreter.<br>
This file defines where everything lives in RAM: stacks, buffers, vectors, variables, etc.<br>
Here’s a detailed breakdown of every section in the listing you uploaded:</p>
<hr>
<h2>🧠 Global Constants</h2>
<pre><code class="language-asm">DSIZE       EQU $80
RSIZE       EQU $80
TIBSIZE     EQU $100   ; 256 bytes , along line!
VARS_SIZE   equ 26*2
</code></pre>

Constant | Meaning
-- | --
DSIZE | Data stack size = 128 bytes. Used by Forth/MINT for pushing/popping runtime data.
RSIZE | Return stack size = 128 bytes. Used for call/return nesting and loop parameters.
TIBSIZE | Text Input Buffer size = 256 bytes — holds user input lines (command text).
VARS_SIZE | 52 bytes (26 variables × 2 bytes each). Each variable corresponds to a letter (A–Z).





<html><head></head><body><p>Perfect — this section is the <strong>heart of the interpreter’s runtime state</strong>.<br>
These “alternate variables” (from <code>altVars:</code> to <code>vLastDef:</code> in <code>ram.asm</code>) are <strong>special two-byte system variables</strong> that MINT/Forth uses internally — one for each letter <strong>a–z</strong>.</p>
<p>They’re memory-resident equivalents of Forth “user variables” that control interpreter modes, arithmetic flags, buffer pointers, loop counters, etc.<br>
Let’s go line-by-line so you can see <em>what each one does</em> and <em>how the interpreter uses it</em> (and how you can use them in assembly or Forth code).</p>
<hr>
<h2>🔠 System Variables (altVars section)</h2>

Symbol | Associated Letter | Size | Description
-- | -- | -- | --
altVars | a | 2 bytes | Reserved slot — often used for temporary, general-purpose storage (user variable “A”).
vByteMode | b | 2 bytes | Byte/Word mode flag. When set → interpreter operates on bytes (8-bit). When clear → 16-bit (word) operations. Used by I/O and arithmetic routines to toggle between single-byte and double-byte stack operations.
vCarry | c | 2 bytes | Carry flag mirror. Holds the carry result from last arithmetic instruction (for multi-precision math). Used by arithmetic words like +, -, *, / to propagate carries and overflows.
(unnamed) | d | 2 bytes | Spare variable, reserved for future system use or user-defined temporary.
(unnamed) | e | 2 bytes | Another spare slot — sometimes used by inner interpreter or serial routines.
vIntFunc | f | 2 bytes | Interrupt function pointer. Points to user-defined Forth word or Z80 routine to be executed when an interrupt occurs. Used with vIntID and INTVEC.
(unnamed) | g | 2 bytes | Unused or general-purpose scratch.
vHeapPtr | h | 2 bytes | Heap pointer. Tracks top of allocated heap memory (e.g., dictionary space for new definitions). When a new word or variable is created, this pointer increases. Equivalent to Forth’s “HERE”.
(unnamed) | i | 2 bytes | Loop index variable. Holds current index (I) in nested DO ... LOOP constructs.
(unnamed) | j | 2 bytes | Outer loop index variable. Used for nested loops (J in Forth).
vTIBPtr | k | 2 bytes | Text Input Buffer pointer. Points to current position within TIB — tracks where the interpreter is reading from in the input line. Used by INTERPRET and WORD.
(unnamed) | l | 2 bytes | Reserved.
(unnamed) | m | 2 bytes | Reserved.
(unnamed) | n | 2 bytes | Reserved.
(unnamed) | o | 2 bytes | Reserved.
(unnamed) | p | 2 bytes | Reserved.
(unnamed) | q | 2 bytes | Reserved.
vRemain | r | 2 bytes | Division remainder. Stores remainder after last / or MOD operation. Useful when performing integer division and needing both quotient and remainder.
vStkStart | s | 2 bytes | Stack base address. Holds the start address of the data stack (dStack). Used for detecting stack underflow/overflow or resetting the stack pointer.
(unnamed) | t | 2 bytes | Reserved.
(unnamed) | u | 2 bytes | Reserved.
vIntID | v | 2 bytes | Interrupt ID. Contains the current interrupt source or code (if multiple interrupt types exist). Often written by ISR before calling vIntFunc.
(unnamed) | w | 2 bytes | Reserved.
(unnamed) | x | 2 bytes | Reserved.
(unnamed) | y | 2 bytes | Reserved.
vLastDef | z | 2 bytes | Last definition name pointer. Points to the most recent word created in the dictionary (used by the compiler to chain word headers). Equivalent to Forth’s LATEST.

<html><head></head><body><p>The <code>TEC-1ROM10.z80.lst</code> file you uploaded contains many code references to the RAM variables defined in <strong><code>ram.asm</code></strong>, which form the core interpreter workspace.<br>
Here’s what my cross-reference of the <code>.lst</code> file shows for each of the key variables declared in <code>ram.asm</code>:</p>
<hr>
<h2>🔧 Variable Cross-References (Where Used in Code)</h2>
<h3><code>vHeapPtr</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> <code>CREATE</code>, <code>ALLOT</code>, and dictionary-building routines.</p>
</li>
<li>
<p><strong>Role:</strong> Points to the “here” address — top of dictionary heap. Each time a new word, constant, or variable is defined, <code>vHeapPtr</code> is read and incremented to allocate new memory space.</p>
</li>
<li>
<p><strong>Typical instructions:</strong></p>
<pre><code class="language-asm">LD HL,(vHeapPtr)
INC HL
LD (vHeapPtr),HL
</code></pre>
<p>The <code>LD</code> and <code>INC</code> pattern shows allocation or memory growth in the heap area.</p>
</li>
</ul>
<hr>
<h3><code>vIntFunc</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Interrupt entry and dispatch routines (usually after <code>INTVEC</code> or <code>NMIVEC</code>).</p>
</li>
<li>
<p><strong>Role:</strong> Holds a pointer to a user-defined interrupt service word or handler. When an interrupt occurs, the dispatcher loads <code>HL,(vIntFunc)</code> and executes via <code>JP (HL)</code> if set.</p>
</li>
<li>
<p><strong>Common sequence:</strong></p>
<pre><code class="language-asm">LD HL,(vIntFunc)
LD A,H
OR L
JP Z,NoIntFunc
JP (HL)
</code></pre>
<p>This conditionally calls the user interrupt routine only if a valid address is stored.</p>
</li>
</ul>
<hr>
<h3><code>vLastDef</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Word definition routines (<code>CREATE</code>, <code>:</code> compiler, <code>DOES&gt;</code> logic).</p>
</li>
<li>
<p><strong>Role:</strong> Points to the last word defined in dictionary memory. The system uses this pointer to chain new definitions (<code>Link → Next</code>).</p>
</li>
<li>
<p><strong>Pattern:</strong></p>
<pre><code class="language-asm">LD (vLastDef),HL     ; after new word name allocated
</code></pre>
<p>This keeps the header linked list of defined words consistent for <code>FIND</code> and <code>SEE</code>.</p>
</li>
</ul>
<hr>
<h3><code>vRemain</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Division and modulo routines.</p>
</li>
<li>
<p><strong>Role:</strong> Stores remainder after an integer division (<code>/</code>, <code>MOD</code>). After performing 16-bit divide (e.g., via repeated subtraction or Z80 <code>DIV</code> subroutine), remainder is written to <code>(vRemain)</code>.</p>
</li>
<li>
<p><strong>Pattern:</strong></p>
<pre><code class="language-asm">LD (vRemain),HL
</code></pre>
<p>Often appears right after quotient is pushed onto the stack.</p>
</li>
</ul>
<hr>
<h3><code>vByteMode</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Arithmetic and I/O routines.</p>
</li>
<li>
<p><strong>Role:</strong> Toggles interpreter mode between 8-bit and 16-bit arithmetic. When non-zero, arithmetic words use 8-bit stack fetches; otherwise, 16-bit.</p>
</li>
<li>
<p><strong>Example code:</strong></p>
<pre><code class="language-asm">LD A,(vByteMode)
OR A
JR Z,WordMode
</code></pre>
<p>to branch between byte/word operations.</p>
</li>
</ul>
<hr>
<h3><code>vCarry</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Multi-precision arithmetic or conditional branching after math.</p>
</li>
<li>
<p><strong>Role:</strong> Mirror of Z80 carry flag (CF) for Forth arithmetic words like <code>+</code>, <code>-</code>, or comparisons.</p>
</li>
<li>
<p><strong>Common use:</strong> Save/restore carry between operations or across interpreter calls.</p>
</li>
</ul>
<hr>
<h3><code>vTIBPtr</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> <code>INTERPRET</code> and <code>WORD</code> routines (text input parsing).</p>
</li>
<li>
<p><strong>Role:</strong> Points into the current input buffer (TIB). As each token is read, this pointer advances.</p>
</li>
<li>
<p><strong>Pattern:</strong></p>
<pre><code class="language-asm">LD HL,(vTIBPtr)
INC HL
LD (vTIBPtr),HL
</code></pre>
<p>This increments through the command line text.</p>
</li>
</ul>
<hr>
<h3><code>vStkStart</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Stack initialization and reset logic.</p>
</li>
<li>
<p><strong>Role:</strong> Stores the <strong>base address of the data stack</strong>; helps detect underflow/overflow or restore stack pointer to initial state on reset or cold start.</p>
</li>
<li>
<p><strong>Typical code:</strong></p>
<pre><code class="language-asm">LD (vStkStart),SP
</code></pre>
</li>
</ul>
<hr>
<h3><code>vIntID</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Interrupt routines (just before calling <code>vIntFunc</code>).</p>
</li>
<li>
<p><strong>Role:</strong> Holds interrupt identifier or channel number. The ISR may update this before jumping to the user handler stored in <code>vIntFunc</code>.</p>
</li>
</ul>
<hr>
<h3><code>vPointer</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> General interpreter loops, memory scanning, or I/O routines.</p>
</li>
<li>
<p><strong>Role:</strong> Temporary pointer register for memory traversal (e.g., scanning dictionary names or moving data blocks).</p>
</li>
</ul>
<hr>
<h3><code>vElse</code></h3>
<ul>
<li>
<p><strong>Used in:</strong> Compiler’s conditional word implementation (<code>IF</code>, <code>ELSE</code>, <code>THEN</code>).</p>
</li>
<li>
<p><strong>Role:</strong> Stores temporary patch address for <code>ELSE</code> jumps while compiling conditionals. When <code>THEN</code> is reached, the address in <code>vElse</code> is resolved to link the correct branch.</p>
</li>
</ul>
<hr>
<h2>🧭 Summary</h2>

Variable | Main Routine Group | Function
-- | -- | --
vHeapPtr | CREATE, ALLOT, dictionary | Tracks heap allocation (“HERE”)
vIntFunc | ISR, INT handler | User interrupt handler pointer
vLastDef | CREATE, :, DOES> | Link to last dictionary word
vRemain | DIV, MOD | Remainder result
vByteMode | Arithmetic, I/O | Byte/word mode flag
vCarry | Math ops | Carry flag mirror
vTIBPtr | INTERPRET, WORD | Input buffer pointer
vStkStart | INIT, RESET | Stack base address
vIntID | ISR | Interrupt identifier
vPointer | General | Temporary data pointer
vElse | Compiler | Conditional jump fixup



<html><head></head><body><p>Here’s a <strong>detailed ASCII flowchart</strong> showing how all the key variables in <code>ram.asm</code> interact inside the TEC-1/MINT runtime environment — how data moves through the interpreter, stacks, heap, and interrupts.</p>
<hr>
<pre><code>┌──────────────────────────────────────────────────────────────────────┐
│                              SYSTEM MEMORY                           │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ TIB  (Text Input Buffer, 256 bytes)                                  │
│  ▸ Holds input line from keyboard or serial                          │
│  ▸ vTIBPtr → points to current parse position                        │
│  ▸ Used by: INTERPRET, WORD                                          │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ INTERPRETER LOOP                                                     │
│  ▸ Reads next token from TIB using vTIBPtr                           │
│  ▸ Searches in dictionary via vLastDef chain                         │
│  ▸ Executes or compiles word                                         │
│     ├─ If immediate, executes directly                               │
│     ├─ If compiling, stores in HEAP (see vHeapPtr)                   │
│     └─ If unknown, parses number and pushes to data stack            │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ DATA STACK (dStack, DSIZE=$80)                                       │
│  ▸ Used for parameter passing and arithmetic                         │
│  ▸ Base address stored in vStkStart                                  │
│  ▸ Overflow/underflow checked vs vStkStart boundaries                │
│  ▸ Arithmetic ops may set vCarry and vByteMode flags                 │
└──────────────────────────────────────────────────────────────────────┘
        │
        ├─────────────────────────────► vCarry : mirror of Z80 CF flag
        │                              vByteMode : 8/16-bit flag
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ RETURN STACK (rStack, RSIZE=$80)                                     │
│  ▸ Holds return addresses &amp; loop indices                             │
│  ▸ i (inner) and j (outer) variables used for DO..LOOP control       │
│  ▸ Used by CALL, NEXT, REPEAT, etc.                                  │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ DICTIONARY / HEAP AREA                                               │
│  ▸ vHeapPtr → current free address ("HERE")                          │
│  ▸ vLastDef → last defined word header ("LATEST")                    │
│  ▸ Used by CREATE, :, ALLOT, DOES&gt;, VARIABLE, CONSTANT               │
│                                                                     │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐          │
│  │ word header 1 │ → │ word header 2 │ → │ word header 3 │ → ...    │
│  └───────────────┘   └───────────────┘   └───────────────┘          │
│       ▲                                ▲                            │
│       │ vLastDef                       │ vHeapPtr                   │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ COMPILER / CONDITIONAL CONTROL                                       │
│  ▸ vElse → stores address to patch for ELSE jumps                    │
│  ▸ Used by IF / ELSE / THEN compiler words                           │
│  ▸ During compilation, jump addresses are resolved via vElse         │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ ARITHMETIC / MATH UNIT                                               │
│  ▸ Performs +, -, *, /, MOD                                          │
│  ▸ vRemain ← remainder of last division                              │
│  ▸ vCarry  ← carry/overflow result                                   │
│  ▸ vByteMode → determines 8-bit or 16-bit ops                        │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ INTERRUPT HANDLING                                                   │
│  ▸ vIntID   : interrupt identifier                                   │
│  ▸ vIntFunc : pointer to user ISR word                               │
│  ▸ INTVEC/NMIVEC : hardware interrupt vectors                        │
│  ▸ ISR sequence:                                                     │
│     1. Save context                                                  │
│     2. Store ID in vIntID                                            │
│     3. Fetch handler from vIntFunc                                   │
│     4. JP (HL) if valid                                              │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ I/O SYSTEM                                                           │
│  ▸ GETCVEC / PUTCVEC → vector addresses for input/output routines    │
│  ▸ BAUD → serial speed                                               │
│  ▸ vPointer → general pointer for I/O buffer traversal               │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ SYSTEM VARIABLES SUMMARY                                             │
│                                                                      │
│  a–z:  user/system variables (2 bytes each)                          │
│  ├─ vByteMode : byte/word flag                                       │
│  ├─ vCarry    : arithmetic carry                                     │
│  ├─ vIntFunc  : ISR function pointer                                 │
│  ├─ vHeapPtr  : dictionary heap pointer                              │
│  ├─ vTIBPtr   : text input pointer                                   │
│  ├─ vRemain   : division remainder                                   │
│  ├─ vStkStart : stack base                                           │
│  ├─ vIntID    : interrupt ID                                         │
│  ├─ vLastDef  : last definition pointer                              │
│  ├─ vPointer  : general memory pointer                               │
│  └─ vElse     : conditional patch address                            │
└──────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│ HEAP / FREE MEMORY                                                   │
│  ▸ Label HEAP: start of unused RAM                                   │
│  ▸ Used for new allocations, buffers, etc.                           │
└──────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h3>🧩 Flow Summary</h3>

Stage | Controlled By | Description
-- | -- | --
Input Parsing | vTIBPtr | Reads text from TIB, tokenizes input
Interpretation | vLastDef, vHeapPtr | Finds or compiles dictionary entries
Execution | rStack, dStack, vByteMode | Runs code using data and return stacks
Arithmetic Ops | vCarry, vRemain | Perform math, store carry/remainder
Control Flow | vElse | Manages IF/ELSE/THEN compilation
Memory Management | vHeapPtr, vPointer | Allocates and references memory
Interrupts | vIntFunc, vIntID, INTVEC | Handles hardware or software interrupts
System State | vStkStart, vByteMode | Maintains consistent runtime environment


<html><head></head><body><p>Excellent 👍 — here’s the <strong>expanded ASCII system schematic</strong> that combines both<br>
1️⃣ <strong>Memory Map layout (addresses &amp; segments)</strong>, and<br>
2️⃣ <strong>Runtime Flow (registers, pointers, variable interactions)</strong><br>
for your TEC-1 / MINT interpreter’s <code>ram.asm</code>.</p>
<p>It shows how Z80 registers interact with each memory region at runtime, where stacks grow, where vectors live, and how the interpreter traverses the heap and dictionary.</p>
<hr>
<pre><code>┌──────────────────────────────────────────────────────────────────────────────┐
│                     TEC-1 / MINT INTERPRETER – RAM MAP + FLOW                 │
└──────────────────────────────────────────────────────────────────────────────┘
           ↑  (Low memory → High memory direction)
           │
           │   .ORG RAMSTART   (typically $8000 or $C000 depending on build)
───────────┼───────────────────────────────────────────────────────────────────
           │
           │  TEXT INPUT BUFFER (TIB)
           │  ┌───────────────────────────────────────────────────────────────┐
$8000 ---&gt; │  TIB: DS $100 (256 bytes)                                       │
           │   ▸ User input line buffer                                      │
           │   ▸ Accessed via (vTIBPtr)                                      │
           │   ▸ Used by WORD, INTERPRET, QUERY                              │
           │   ▸ Usually filled via GETCVEC vector                           │
           │                                                                 │
           │   Z80 Regs:                                                     │
           │    HL ↔ (vTIBPtr)  = current position in input                  │
           │    A  = current character                                       │
           │                                                                 │
           │   After parse → token pushed to stack                           │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  RETURN STACK  (RSIZE = $80 bytes)
           │  ┌───────────────────────────────────────────────────────────────┐
$8100 ---&gt; │  rStack: DS $80                                                 │
           │   ▸ Used for RETURN addresses, loop indices                     │
           │   ▸ Stack grows DOWNWARDS (SP ↓)                                │
           │   ▸ Registers: SP = top of Return Stack                         │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  DATA STACK  (DSIZE = $80 bytes)
           │  ┌───────────────────────────────────────────────────────────────┐
$8180 ---&gt; │  dStack: DS $80                                                 │
           │   ▸ Operand and parameter stack                                 │
           │   ▸ Grows DOWN (SP ↓)                                           │
           │   ▸ Base address stored in (vStkStart)                          │
           │   ▸ Arithmetic ops pop/push here                                │
           │                                                                 │
           │   Z80 Regs:                                                     │
           │    SP = stack pointer                                           │
           │    HL = top value                                               │
           │                                                                 │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  TEMPORARIES / POINTERS
           │  ┌───────────────────────────────────────────────────────────────┐
$8200 ---&gt; │  tbPtr, vTemp1, vTemp2                                         │
           │   ▸ Scratch 16-bit pointers                                     │
           │   ▸ Used for temporary math, I/O, and string ops                │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  INTERRUPT / SERVICE VECTORS
           │  ┌───────────────────────────────────────────────────────────────┐
$8210 ---&gt; │  RST08–RST30, BAUD, INTVEC, NMIVEC, GETCVEC, PUTCVEC           │
           │   ▸ 2-byte each (jump table / vectors)                         │
           │   ▸ Pointers to service routines                               │
           │   ▸ (BAUD) = serial speed param                                │
           │   ▸ (INTVEC) = main ISR entry                                  │
           │   ▸ (GETCVEC)/(PUTCVEC) = serial console I/O                   │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  OPCODE / ALTCODE TABLES
           │  ┌───────────────────────────────────────────────────────────────┐
$8300 ---&gt; │  opcodes[], altCodes[]                                         │
           │   ▸ Interpreter lookup tables                                  │
           │   ▸ map ASCII tokens → word codes                              │
           │   ▸ 0x80-32 bytes for main, 26 bytes alt                       │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  VARIABLE TABLES
           │  ┌───────────────────────────────────────────────────────────────┐
$8400 ---&gt; │  vars[26×2] and defs[26×2]                                     │
           │   ▸ A–Z user variable storage (16-bit each)                     │
           │   ▸ defs[] used for symbol/word headers                        │
           │   ▸ Accessed by @, ! operations                                │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  SYSTEM VARIABLES (altVars) – 2 bytes each                      │
           │  ┌───────────────────────────────────────────────────────────────┐
$8468 ---&gt; │  a: reserved                                                   │
           │  b: vByteMode  → byte/word flag                                │
           │  c: vCarry     → math carry flag                               │
           │  f: vIntFunc   → user ISR pointer                              │
           │  h: vHeapPtr   → “HERE” (top of dictionary heap)               │
           │  k: vTIBPtr    → TIB read pointer                              │
           │  r: vRemain    → remainder from last DIV/MOD                   │
           │  s: vStkStart  → base of data stack                            │
           │  v: vIntID     → interrupt identifier                          │
           │  z: vLastDef   → pointer to last word header                   │
           │     vPointer   → scratch pointer for I/O and memory ops        │
           │     vElse      → compiler conditional patch addr               │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  HEAP / DICTIONARY SPACE
           │  ┌───────────────────────────────────────────────────────────────┐
$8500 ---&gt; │  HEAP: dynamic dictionary region                               │
           │   ▸ Used by CREATE, :, CONSTANT, VARIABLE                      │
           │   ▸ Each word header:                                          │
           │        [link][flags][name][code][body]                         │
           │   ▸ vHeapPtr points to next free byte                          │
           │   ▸ vLastDef points to last header (for linking)               │
           │   ▸ Expands upward until end of available RAM                  │
           │                                                                 │
           │   Example chain:                                                │
           │     vLastDef → "STAR" → "MINT" → "DROP" → ...                   │
           │                        ↑                                        │
           │                        vHeapPtr = next free address             │
           └─────────────────────────────────────────────────────────────────┘
           │
───────────┼───────────────────────────────────────────────────────────────────
           │  FREE RAM AREA (available for heap growth, buffers, etc.)       │
           │  └───────────────────────────────────────────────────────────────┘
           │
           ▼
───────────┴───────────────────────────────────────────────────────────────────
                ↑
                │
                │  EXECUTION FLOW SUMMARY
                │
                │   ▸ Interpreter starts → sets SP = dStack top
                │   ▸ Reads command via (GETCVEC) into TIB
                │   ▸ Sets (vTIBPtr) = TIB
                │   ▸ Loop: fetch word → lookup via (vLastDef)
                │   ▸ Execute or compile into HEAP
                │   ▸ Update (vHeapPtr)
                │   ▸ If arithmetic → update (vCarry), (vRemain)
                │   ▸ If interrupt → JP (vIntFunc)
                │
───────────┬───────────────────────────────────────────────────────────────────
           ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Z80 REGISTER USAGE MAP                                                       │
│──────────────────────────────────────────────────────────────────────────────│
│ HL  → general pointer (often mirrors vPointer, vHeapPtr, vTIBPtr)            │
│ DE  → secondary pointer / data transfer                                      │
│ BC  → counters, sizes                                                        │
│ SP  → data or return stack pointer                                           │
│ IX/IY → base for system variables (optional indexing)                        │
│ AF  → condition flags; Carry mirrored to (vCarry)                            │
└──────────────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h3>🧩 How It All Ties Together</h3>

Flow Segment | Controlled By | Description
-- | -- | --
Input Handling | TIB, vTIBPtr | Reads user text; parses tokens.
Execution | dStack, rStack, SP, vByteMode | Executes primitives; maintains call/return and operands.
Dictionary Management | vHeapPtr, vLastDef, HEAP | Stores new definitions; maintains word links.
Arithmetic Unit | vCarry, vRemain, vByteMode | Holds carry/remainder after arithmetic ops.
Control Flow Compiler | vElse | Manages conditional patch addresses in compiled words.
Interrupt Handling | vIntFunc, vIntID, INTVEC, NMIVEC | Handles ISR calls; user-definable via Forth word.
Stack Base Tracking | vStkStart | Ensures proper stack reset and overflow detection.
I/O Routines | GETCVEC, PUTCVEC, BAUD | Vectorized input/output and serial speed control.


