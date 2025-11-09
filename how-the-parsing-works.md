I'll examine your MINT Octave interpreter to explain how the parsing works, particularly focusing on the examples you've shown.Based on your MINT Octave interpreter code, here's how the parsing works and why you're seeing those different behaviors:

## Tokenization Process

The parsing happens in two main stages:

### 1. **Tokenization** (`tokenize_with_strings` function)
The tokenizer splits the input line into discrete tokens using these rules:

- **Spaces are critical delimiters** - When the tokenizer encounters a space or tab (lines 1965-1970), it:
  - Saves any accumulated characters as a token
  - Resets the current token buffer
  - Continues parsing

- **Single-character operators** are automatically separated (line 1862):
  ```matlab
  single_char_ops = '{};[]()''\"$%!.,~&|^<>=+*/';
  ```
  These characters (including `?` and `!`) are always treated as individual tokens when encountered.

### 2. **Token Execution** (`execute_token` function)
Each token is then processed in sequence:
- Variables (like `b`) are looked up and their value pushed to stack
- Numbers are converted and pushed to stack  
- Operators execute their associated functions

## Why Your Examples Behave Differently

**`b 1 ? .` works:**
- Tokenizes to: `['b', '1', '?', '.']`
- `b` → pushes array reference to stack
- `1` → pushes index 1 to stack
- `?` → array read operation (pops index and array, pushes element)
- `.` → print top of stack

**`b 1? .` fails:**
- Tokenizes to: `['b', '1?', '.']`
- `b` → pushes array reference to stack
- `1?` → treated as a single token! The tokenizer doesn't recognize this as a valid:
  - Variable name (doesn't match the pattern)
  - Number (contains non-numeric characters)
  - Built-in word
- Results in "Unknown word: 1?"

## The Critical Rule

The `?` character is in the `single_char_ops` list, meaning it **only gets separated as its own token when there's a space before it** or when it's the first character after another single-char operator.

Without the space, `1?` becomes a single token that the interpreter can't recognize, rather than two separate tokens `1` and `?`.

This is why whitespace is so important in your MINT interpreter - it's not just for readability, it's essential for correct tokenization of operators that follow other tokens.

///////

I'll examine the Z80 assembly implementation of MINT to understand how parsing works at the machine code level.## Z80 MINT vs Octave MINT Parsing: Fundamental Differences

The Z80 assembly MINT uses a **completely different parsing approach** from your Octave implementation:

### Z80 MINT: Character-by-Character Direct Dispatch

1. **No Tokenization Phase** - The Z80 version doesn't tokenize at all! It processes characters directly:
   ```assembly
   NEXT:
   INC   bc           ; Move to next character in TIB
   LD    a,(bc)       ; Get the character
   SUB   "!"          ; Convert to table index (! is first printable char)
   JR    c,NEXT       ; Skip if below !
   LD    L,A          ; Use as index into opcodes table
   JP    (hl)         ; Jump directly to routine
   ```

2. **Direct Character-to-Function Mapping** - Each ASCII character from `!` to `~` has a direct entry in the opcodes table:
   - `?` at position `?`-`!` = entry pointing to `question_` routine
   - `1` at position `1`-`!` = entry pointing to `num_` routine
   - Space and control chars below `!` are simply skipped

3. **No Space Requirements** - In Z80 MINT:
   - `b1?.` would execute as: `b` → `1` → `?` → `.`
   - Each character dispatches immediately to its handler
   - No parsing errors possible for character sequences

### Octave MINT: Token-Based Processing

1. **Two-Phase Processing**:
   - **Phase 1**: Tokenize into words (space-delimited)
   - **Phase 2**: Execute each token sequentially

2. **Space-Dependent Tokenization**:
   - Spaces are critical boundaries
   - `?` is in the single-char operators list
   - Without spaces, characters merge into unrecognized tokens

### Key Architectural Difference

**Z80 MINT** treats the input like this:
```
Input: "b1?."
Process: 'b'(push var) → '1'(push num) → '?'(array read) → '.'(print)
```

**Octave MINT** treats the input like this:
```
Input: "b 1 ? ."
Tokens: ['b', '1', '?', '.']
Process: lookup('b') → lookup('1') → lookup('?') → lookup('.')

Input: "b1?."  
Tokens: ['b1?.'] 
Process: lookup('b1?.') → ERROR: Unknown word
```

### Why This Matters

The Z80 version's character-dispatch design means:
- **More compact code** - No spaces needed between single-char operations
- **Faster execution** - No tokenization overhead
- **Limited flexibility** - Each character can only have one meaning
- **No multi-character operators** - Everything is single character (except `/` commands)

Your Octave version's token-based design allows:
- **Multi-character words** - Variables like `foo`, operators like `**`
- **Better readability** - Spaces make code clearer
- **More complex parsing** - Can handle strings, arrays, special operators
- **Required spacing** - Must separate operators with spaces

This is why `b1?.` works in original Z80 MINT but fails in your Octave implementation - they're fundamentally different parsing architectures!

////////////

You're absolutely right! Let me look more closely at how the Z80 MINT handles two-character commands.Excellent question! After examining the Z80 MINT code more carefully, here's how it actually handles multi-character commands:

## Two Different Types of Multi-Character Commands

### 1. **Slash Commands (/X)** - True Two-Character Commands

When MINT encounters a `/` character, it:
1. Jumps to the `SLASH_` routine
2. **Consumes the next character** immediately (INC bc; LD a,(bc))
3. Dispatches based on that second character

```assembly
SLASH_:
    INC   bc         ; Move to next character
    LD    a,(bc)     ; Get the character after /
    CP    "A"        ; Check if it's A-Z
    JR    nc,altCode ; Jump to alternate code handler
    ...
```

So `/K` (read key), `/N` (newline), `/G` (go), etc. are processed as **atomic two-character units**. The key insight: **no space is needed** between `/` and the following character because the slash handler automatically consumes the next character.

### 2. **User-Defined Words (A-Z)** - Still Single Character!

Looking at the opcodes table:
```assembly
;*Macro unroll:  REPDAT 26, lsb(call_)  ; call a command A, B ....Z
DB   (26 | $80)   ; 26 x repeat 
DB   lsb(call_)   ; All uppercase letters A-Z call the CALL_ routine
```

When MINT encounters an uppercase letter A-Z:
- It's still a **single character** dispatch
- But it jumps to `CALL_` which then looks up the definition for that letter
- The definition itself contains a sequence of MINT commands

### 3. **Colon Definitions (:X ... ;)** - Definition Time Multi-Character

The `:` character triggers definition mode:
```assembly
COLON_:
    INC   bc         ; Get next character (the name)
    LD    a,(bc)     ; This will be A-Z
    LD    (vLastDef),a  ; Store as the name
    ...
    ; Continue reading characters until ; is found
```

But once defined, you call it with just the single letter!

## Key Insight: Everything is Still Character-by-Character!

Even with these "multi-character" constructs, the Z80 MINT **still processes character-by-character**:

- `/K` works because `/` is programmed to consume the next character
- `A` (uppercase) works as a single character that calls a stored definition
- `:A 123 + ;` defines A, but afterwards you just use `A` alone

## Why This Works Without Spaces

In your example `b1?.`:
- `b` → push variable b
- `1` → push number 1
- `?` → array access
- `.` → print

But if you had `/K1?.`:
- `/` → consumes `K` → read key operation
- `1` → push number 1
- `?` → array access
- `.` → print

The crucial difference from your Octave implementation is that Z80 MINT:
1. **Never tokenizes** - it processes the stream character by character
2. **Special characters know their arity** - `/` knows to consume one more character
3. **No lookahead needed** for most operations - each character is self-contained

Your Octave MINT tokenizes first, so `1?` becomes a single token that doesn't match any known word. The Z80 version never creates tokens - it just executes `1` then `?` sequentially.

This is why the Z80 version can be so compact - you can write `5A!` to store 5 in variable A, while your Octave version needs `5 A !` with spaces to create three separate tokens!

//////

Great question! Let me look at how backslash (`\`) is handled in the Z80 MINT.## The Backslash (`\`) in Z80 MINT: Mode Setting, Not Multi-Character

Based on the code analysis, the backslash in Z80 MINT serves a completely different purpose than creating multi-character commands:

### Backslash Sets Byte Mode

The `\` character is a **mode-switching operator** that affects how subsequent variable operations work:

```assembly
BSLASH_:      
    JR   setByteMode   ; Set mode to 8-bit (byte) access
```

When you use `\`:
1. It sets a global flag (`vByteMode`) to $FF
2. This affects how variables are read/written
3. Variables are normally 16-bit (2 bytes) in Z80 MINT
4. With byte mode set, only the low byte is accessed

### How It Works in Practice

Normal mode (16-bit):
```
100 a !    ; Store 100 (0x0064) in variable 'a' - stores 2 bytes
a .        ; Prints 100
```

Byte mode (8-bit):
```
256 a !    ; Store 256 (0x0100) in variable 'a' 
\ a .      ; Backslash sets byte mode, then read 'a' - gets only low byte (0x00)
           ; Prints 0
```

### Key Points About Backslash

1. **It's NOT a two-character command prefix** - It's a single-character mode setter
2. **It affects the NEXT operation** - Sets a mode that gets reset after the next variable access
3. **Auto-resets** - After a variable operation, mode returns to 16-bit:

```assembly
VAR_:
    ...
    PUSH  de
    JR    resetByteMode  ; Always reset after variable access
```

### Comparison with Slash (`/`)

The key difference:
- **Slash (`/`)**: Consumes the next character to form a two-character command
- **Backslash (`\`)**: Sets a mode flag that affects the next variable operation

So in the Z80 MINT:
- `/K` = slash consumes K, executes key input command
- `\a` = backslash sets byte mode, then `a` is processed as a byte-mode variable access

### Why This Design?

In Z80 assembly:
- Memory is often byte-addressable
- Sometimes you need to access just the low or high byte of a 16-bit value
- Backslash provides a compact way to switch between byte and word access
- Useful for I/O ports, character manipulation, or working with 8-bit hardware registers

This is another example of how the Z80 MINT's character-by-character processing allows for very compact but powerful operations - a single `\` character completely changes how the next variable access works!

//////////

Here's a comprehensive ASCII flowchart of how Z80 MINT interprets everything:

```
                              ┌─────────────────────┐
                              │   START/INTERPRET   │
                              │  Initialize BC = 0  │
                              │   (TIB pointer)     │
                              └──────────┬──────────┘
                                         │
                              ┌──────────▼──────────┐
                              │   WAITCHAR Loop     │
                              │  Get character from │
                              │   serial/keyboard   │
                              └──────────┬──────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
              ┌─────▼─────┐        ┌────▼────┐         ┌─────▼─────┐
              │  char < 32 │        │ char=32 │         │  char > 32│
              │  (control) │        │ (space) │         │  (visible)│
              └─────┬─────┘        └────┬────┘         └─────┬─────┘
                    │                    │                    │
         ┌──────────┼──────────┐        │                    │
         │          │          │        │                    │
    ┌────▼───┐ ┌───▼───┐ ┌───▼───┐    │              ┌─────▼─────┐
    │ CR(0D) │ │ BS(08)│ │Ctrl-X │    │              │ Store in  │
    │  ETX   │ │ backup│ │macros │    │              │   TIB[BC] │
    └────┬───┘ └───────┘ └───────┘    │              │   BC++    │
         │                              │              └─────┬─────┘
         │                              │                    │
    ┌────▼────────────────────────────────────────────────────┘
    │  TIB buffer continues filling...
    │  Until CR is pressed
    └────┬────────────────────────────┐
         │                            │
    ┌────▼───┐                        │
    │Add ETX │                        │
    │ (0x03) │                        │
    └────┬───┘                        │
         │                            │
    ═════╪═══════════════════════════╧════════════════════════
         │       EXECUTION PHASE (NEXT routine)
         │       BC now points to start of TIB
    ┌────▼─────────────────────────────┐
    │            NEXT:                 │
    │    INC BC  (next character)      │
    │    LD A,(BC)  (fetch it)         │
    └────┬─────────────────────────────┘
         │
    ┌────▼─────────────────────────────┐
    │        Character Analysis         │
    └────┬─────────────────────────────┘
         │
         ├─[A = 0x00]──► EXIT (return from definition)
         │
         ├─[A = 0x03]──► ETX (end of line, restart INTERPRET)
         │
         ├─[A < '!']───► Skip (space, control chars) → NEXT
         │
         └─[A >= '!']──┐
                       │
              ┌────────▼────────────────┐
              │   SUB '!' (0x21)        │
              │  A = index into table   │
              │  HL = opcodes + A       │
              │  L = (HL) - jump addr  │
              │  JP (HL) - execute!    │
              └────────┬────────────────┘
                       │
    ┌──────────────────┼─────────────────────────────────────┐
    │                  │                                     │
    │         OPCODE TABLE DISPATCH                          │
    │         (Each char '!' to '~')                         │
    │                                                         │
    ├─ '!' (21h) ───► BANG_ (store/assign)                  │
    ├─ '"' (22h) ───► DUP_ (duplicate TOS)                  │
    ├─ '#' (23h) ───► HEX_ (hex number input)               │
    ├─ '$' (24h) ───► SWAP_ (swap top 2)                    │
    ├─ '%' (25h) ───► OVER_ (copy 2nd to top)                │
    ├─ '&' (26h) ───► ROT_ (rotate 3)                        │
    ├─ ''' (27h) ───► DROP_ (discard TOS)                   │
    ├─ '(' (28h) ───► LPAREN_ (start loop)                   │
    ├─ ')' (29h) ───► RPAREN_ (end loop)                     │
    ├─ '*' (2Ah) ───► STAR_ (multiply)                       │
    ├─ '+' (2Bh) ───► PLUS_ (add)                            │
    ├─ ',' (2Ch) ───► COMMA_ (print hex)                     │
    ├─ '-' (2Dh) ───► MINUS_ (subtract)                      │
    ├─ '.' (2Eh) ───► DOT_ (print decimal)                   │
    ├─ '/' (2Fh) ───┬─► SLASH_ ──┐                           │
    │              │             │                           │
    │              │      ┌──────▼────────┐                  │
    │              │      │ INC BC        │                  │
    │              │      │ LD A,(BC)     │                  │
    │              │      │ Get next char │                  │
    │              │      └──────┬────────┘                  │
    │              │             │                           │
    │              │      ┌──────▼────────────┐             │
    │              │      │ Is it A-Z?        │             │
    │              │      ├─YES─► /A commands │             │
    │              │      │      (/G, /K, /N) │             │
    │              │      ├─NO──► Is it a-z?  │             │
    │              │      │      (/i, /j vars)│             │
    │              │      └─NO──► DIV_ (÷)    │             │
    │              │                           │             │
    ├─ '0'-'9' ────┴─► NUM_ ──────┐                         │
    │                             │                          │
    │                    ┌────────▼────────┐                 │
    │                    │ Build number:   │                 │
    │                    │ While digit:    │                 │
    │                    │  n = n*10 + d   │                 │
    │                    │  INC BC         │                 │
    │                    │ DEC BC at end   │                 │
    │                    │ PUSH number     │                 │
    │                    └─────────────────┘                 │
    │                                                        │
    ├─ ':' (3Ah) ───► COLON_ ─────┐                         │
    │                             │                          │
    │                    ┌────────▼────────┐                 │
    │                    │ INC BC         │                 │
    │                    │ Get name (A-Z)  │                 │
    │                    │ Store at defs[x]│                 │
    │                    │ Copy until ';'  │                 │
    │                    └─────────────────┘                 │
    │                                                        │
    ├─ ';' (3Bh) ───► SEMI_ (end definition)                │
    ├─ '<' (3Ch) ───► LT_ (less than)                        │
    ├─ '=' (3Dh) ───► EQ_ (equal)                            │
    ├─ '>' (3Eh) ───► GT_ (greater than)                     │
    ├─ '?' (3Fh) ───► QUESTION_ (array read)                │
    ├─ '@' (40h) ───► AT_ (nop/special)                      │
    │                                                        │
    ├─ 'A'-'Z' ─────► CALL_ ─────┐                          │
    │                             │                          │
    │                    ┌────────▼────────┐                 │
    │                    │ Lookup defs[x]  │                 │
    │                    │ Get address     │                 │
    │                    │ RPUSH BC        │                 │
    │                    │ BC = definition │                 │
    │                    │ Jump to NEXT    │                 │
    │                    └─────────────────┘                 │
    │                                                        │
    ├─ '[' (5Bh) ───► LBRACK_ (array literal)               │
    ├─ '\' (5Ch) ───► BSLASH_ (set byte mode)               │
    ├─ ']' (5Dh) ───► RBRACK_ (end array)                   │
    ├─ '^' (5Eh) ───► CARET_ (xor)                          │
    ├─ '_' (5Fh) ───► UNDERSCORE_ (nop)                     │
    ├─ '`' (60h) ───► GRAVE_ (print string until `)         │
    │                                                        │
    ├─ 'a'-'z' ─────► VAR_ ──────┐                          │
    │                             │                          │
    │                    ┌────────▼────────┐                 │
    │                    │ Lookup vars[x]  │                 │
    │                    │ If byte mode:   │                 │
    │                    │   Push 8-bit    │                 │
    │                    │ Else:           │                 │
    │                    │   Push 16-bit   │                 │
    │                    │ Reset mode      │                 │
    │                    └─────────────────┘                 │
    │                                                        │
    ├─ '{' (7Bh) ───► LBRACE_ (comment start)               │
    ├─ '|' (7Ch) ───► PIPE_ (or)                             │
    ├─ '}' (7Dh) ───► RBRACE_ (comment end)                 │
    └─ '~' (7Eh) ───► TILDE_ (rotate stack)                 │
                                                              │
         After executing primitive, return to NEXT ──────────┘


SPECIAL SEQUENCES:
==================

Colon Definition:           Slash Commands:           Number Building:
:A 123 + ;                  /K → read key            123 → push(123)
                           /N → newline             #FF → push(255)
1. ':' executed            /G → go/execute
2. INC BC → 'A'            /i → loop var i          Array Access:
3. Store location          /C → print char          a 5 ? → a[5]
4. Copy chars to heap                               
5. Until ';' found         1. '/' executed          Byte Mode:
6. Save in defs['A']       2. INC BC                \a → byte access
                           3. Check next char       1. '\' sets mode
                           4. Jump to handler       2. 'a' uses mode
                                                   3. Mode resets

EXECUTION FLOW:
===============
1. Character-by-character execution, no tokenization
2. Each visible char (≥'!') dispatches through jump table
3. Some chars consume next char (/, :)
4. Numbers consume multiple digits
5. Stack operations between each primitive
6. BC = instruction pointer through TIB or definition
7. IX = return stack for nested calls
8. IY = cached NEXT routine address for speed
```

This flowchart shows how Z80 MINT's interpreter is remarkably simple yet powerful - everything routes through a single character dispatch table, with special handling for just a few cases (numbers, slash commands, and colon definitions). The beauty is in its minimalism - no tokenization, no parsing phase, just direct character-to-action execution!

//////


Here's a simplified ASCII flowchart showing WHAT Z80 MINT does with each character:

```
                        ┌──────────────────┐
                        │  Read Character  │
                        └────────┬─────────┘
                                 │
                ┌────────────────┼────────────────┐
                │                │                │
         ┌──────▼──────┐  ┌─────▼──────┐  ┌─────▼──────┐
         │   CONTROL   │  │   SPACE    │  │  VISIBLE   │
         │   (< 32)    │  │            │  │  (> 32)    │
         └──────┬──────┘  └─────┬──────┘  └─────┬──────┘
                │                │                │
                │                │                │
         ┌──────▼──────┐         │                │
         │             │         │                │
         │ CR = Execute│    Do Nothing      ┌─────▼─────┐
         │ BS = Delete │         │          │  Process  │
         │ ^E = Edit   │         │          │Character  │
         │ ^S = Stack  │         ▼          └─────┬─────┘
         └─────────────┘    Go to next            │
                            character              │
                                                  │
    ╔═════════════════════════════════════════════╧═══════════════════════════╗
    ║                         CHARACTER FUNCTIONS                              ║
    ╠══════════════════════════════════════════════════════════════════════════╣
    ║                                                                           ║
    ║  NUMBERS           VARIABLES        OPERATORS         ARRAYS             ║
    ║  ────────          ─────────        ─────────         ──────             ║
    ║  0-9 → Number      a-z → Get value  + → Add           [ ] → Array        ║
    ║  #FF → Hex number  A-Z → Run macro  - → Subtract      ? → Read array     ║
    ║                    ! → Store value  * → Multiply      ?! → Write array   ║
    ║                    \ → Byte mode    / → Divide        /S → Array size    ║
    ║                                     % → Modulo                           ║
    ║                                                                          ║
    ║  STACK             LOGIC            I/O               FLOW               ║
    ║  ─────             ─────            ───               ────               ║
    ║  " → Duplicate     < → Less than    . → Print number  ( ) → Loop         ║
    ║  ' → Drop          > → Greater      , → Print hex     /W → While         ║
    ║  $ → Swap          = → Equal        /K → Read key     /E → Else          ║
    ║  % → Over          & → AND          /C → Print char   /T → True          ║
    ║  ~ → Rotate        | → OR           /N → New line     /F → False         ║
    ║                    ^ → XOR          /I → Input port   /U → Unlimited     ║
    ║                                     /O → Output port                     ║
    ║                                     `text` → Print                      ║
    ║                                                                          ║
    ║  DEFINITIONS       SPECIAL          COMMENTS                             ║
    ║  ───────────       ───────          ────────                             ║
    ║  :A ... ; → Define /G → Execute     { } → Comment                        ║
    ║  A → Call macro    /X → Run code    // → Line comment                    ║
    ║  @ → Anonymous     /Z → Edit macro                                       ║
    ║                    /P → Prompt                                           ║
    ║                    /V → Variable address                                 ║
    ║                    /D → Stack depth                                      ║
    ║                    /A → Allocate memory                                  ║
    ║                                                                          ║
    ╚═══════════════════════════════════════════════════════════════════════════╝

    EXECUTION RULES:
    ================
    • NO SPACES NEEDED between single characters: b1?. works
    • Slash commands take next character: /K reads keyboard  
    • Colon definitions take name + code: :A 123 ; defines A
    • Numbers consume all digits: 123 becomes one number
    • Everything else is single character
    • Execute from left to right, character by character
    • Upper case letters (A-Z) call user definitions
    • Lower case letters (a-z) are variables
    
    EXAMPLES:
    =========
    5 3 + .          → Calculate 5+3, print result (8)
    10 a !           → Store 10 in variable 'a'
    a 1 + a !        → Increment 'a' by 1
    :F a 2 * a ! ;   → Define F to double 'a'
    5(i.)            → Loop 5 times printing counter
    b1?.             → Get element 1 from array b and print
    /K65=/T/F        → Read key, check if 'A', push true/false
```

This shows WHAT each character does in Z80 MINT without the implementation details - just the function of each character and how they combine to make programs.



////////

Here's a comprehensive ASCII flowchart showing WHAT and HOW the Octave MINT interpreter works:

```
                        ┌──────────────────┐
                        │   READ LINE      │
                        │   from user      │
                        └────────┬─────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   TOKENIZE_WITH_STRINGS │
                    │   Phase 1: Parse Line   │
                    └────────────┬────────────┘
                                 │
    ╔════════════════════════════╧══════════════════════════════════╗
    ║                    TOKENIZATION PROCESS                        ║
    ╠════════════════════════════════════════════════════════════════╣
    ║                                                                 ║
    ║  Start with: empty token buffer, empty token list              ║
    ║                                                                 ║
    ║  For each character:                                           ║
    ║  ┌──────────────────────────────────────────┐                 ║
    ║  │                                          │                 ║
    ║  ├─ // → Stop, ignore rest (comment)        │                 ║
    ║  │                                          │                 ║
    ║  ├─ SPACE/TAB ──────────────┐               │                 ║
    ║  │                          ▼               │                 ║
    ║  │              ┌───────────────────┐       │                 ║
    ║  │              │ Save current token│       │                 ║
    ║  │              │ Clear buffer      │       │                 ║
    ║  │              └───────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ `-` (backtick) ─────────┐               │                 ║
    ║  │                          ▼               │                 ║
    ║  │              ┌───────────────────┐       │                 ║
    ║  │              │ Scan until next ` │       │                 ║
    ║  │              │ Save as one token │       │                 ║
    ║  │              └───────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ / (slash) ──────────────┐               │                 ║
    ║  │                          ▼               │                 ║
    ║  │       ┌──────────────────────────┐       │                 ║
    ║  │       │ Check next chars for:    │       │                 ║
    ║  │       │ /sin /cos /tan (4 chars) │       │                 ║
    ║  │       │ /abs /exp /log (4 chars) │       │                 ║
    ║  │       │ /atan2 /floor (6 chars)  │       │                 ║
    ║  │       │ /K /N /G etc (2 chars)   │       │                 ║
    ║  │       │ If match: take as token  │       │                 ║
    ║  │       │ Else: just '/' token     │       │                 ║
    ║  │       └──────────────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ - (minus) ──────────────┐               │                 ║
    ║  │                          ▼               │                 ║
    ║  │       ┌──────────────────────────┐       │                 ║
    ║  │       │ Next char a digit?       │       │                 ║
    ║  │       │ YES: Start negative num  │       │                 ║
    ║  │       │ NO: Separate '-' token   │       │                 ║
    ║  │       └──────────────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ SINGLE_CHAR_OPS ───────┐                │                 ║
    ║  │  { } ; [ ] ( ) ' " $ %  ▼                │                 ║
    ║  │  ! . , ~ & | ^ < > = +  │                │                 ║
    ║  │  * /                     │                │                 ║
    ║  │       ┌──────────────────────────┐       │                 ║
    ║  │       │ Save current buffer      │       │                 ║
    ║  │       │ Save char as own token   │       │                 ║
    ║  │       │ Clear buffer             │       │                 ║
    ║  │       └──────────────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ ** (double star) ──────┐                │                 ║
    ║  │                         ▼                │                 ║
    ║  │              ┌───────────────────┐       │                 ║
    ║  │              │ Save as '**' token│       │                 ║
    ║  │              └───────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  ├─ ?! (array write) ──────┐                │                 ║
    ║  │                         ▼                │                 ║
    ║  │              ┌───────────────────┐       │                 ║
    ║  │              │ Save as '?!' token│       │                 ║
    ║  │              └───────────────────┘       │                 ║
    ║  │                                          │                 ║
    ║  └─ OTHER CHARS ───────────┐                │                 ║
    ║                            ▼                │                 ║
    ║                ┌───────────────────┐       │                 ║
    ║                │ Add to buffer     │       │                 ║
    ║                └───────────────────┘       │                 ║
    ║                                             │                 ║
    ╚═════════════════════════════════════════════╧═════════════════╝
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   TOKEN LIST CREATED   │
                    │ e.g. ['b', '1', '?','.']│
                    └────────────┬───────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   INTERPRET_LINE        │
                    │   Phase 2: Execute      │
                    └────────────┬────────────┘
                                 │
    ╔════════════════════════════╧══════════════════════════════════╗
    ║                    EXECUTION PROCESS                           ║
    ╠════════════════════════════════════════════════════════════════╣
    ║                                                                 ║
    ║  For each token in list:                                       ║
    ║                                                                 ║
    ║  ┌─────────────────────────────────────────┐                  ║
    ║  │           EXECUTE_TOKEN                 │                  ║
    ║  └──────────────┬──────────────────────────┘                  ║
    ║                 │                                              ║
    ║   ┌─────────────┼──────────────────┐                         ║
    ║   │             │                  │                          ║
    ║   │      Check Token Type           │                          ║
    ║   │             │                  │                          ║
    ║   ├─ `string` ──┼──────────────────┤                         ║
    ║   │             ▼                  │                          ║
    ║   │    Print string content         │                          ║
    ║   │                                │                          ║
    ║   ├─ Colon Definition──────────────┤                         ║
    ║   │  (in colon_defs map)           │                          ║
    ║   │             ▼                  │                          ║
    ║   │    Execute token sequence       │                          ║
    ║   │    recursively                 │                          ║
    ║   │                                │                          ║
    ║   ├─ Built-in Word─────────────────┤                         ║
    ║   │  (in dict map)                 │                          ║
    ║   │             ▼                  │                          ║
    ║   │    Call function handle:       │                          ║
    ║   │    stack = dict(tok)(stack)    │                          ║
    ║   │                                │                          ║
    ║   ├─ Variable Name─────────────────┤                         ║
    ║   │  (matches [a-z]{1,3})          │                          ║
    ║   │             ▼                  │                          ║
    ║   │    Push vars(tok) or 0         │                          ║
    ║   │                                │                          ║
    ║   ├─ Hex Number────────────────────┤                         ║
    ║   │  (starts with #)               │                          ║
    ║   │             ▼                  │                          ║
    ║   │    Convert and push            │                          ║
    ║   │                                │                          ║
    ║   ├─ Number────────────────────────┤                         ║
    ║   │  (str2double succeeds)         │                          ║
    ║   │             ▼                  │                          ║
    ║   │    Push to stack                │                          ║
    ║   │                                │                          ║
    ║   └─ Unknown───────────────────────┤                         ║
    ║                 ▼                  │                          ║
    ║         ERROR: Unknown word         │                          ║
    ║                                    │                          ║
    ╚════════════════════════════════════╧══════════════════════════╝

    SPECIAL CONSTRUCTS:
    ═══════════════════
    
    Arrays:                     Loops:                  Definitions:
    [ 1 2 3 ]                  5 ( i . )               :foo 2 * ;
    ┌──────────┐               ┌──────────┐           ┌──────────┐
    │See '[' token│            │See '(' token│         │See ':' prefix│
    │Collect until ']'│        │Extract body│          │Capture tokens│
    │Create array│             │Pop count│             │Store in map│
    │Push to stack│            │Execute n times│       │Until ';'│
    └──────────┘               └──────────┘           └──────────┘

    KEY DIFFERENCES FROM Z80 MINT:
    ═══════════════════════════════
    
    Z80 MINT                        OCTAVE MINT
    --------                        -----------
    • No tokenization               • Must tokenize first
    • Character-by-character        • Token-by-token execution  
    • b1?. works                    • b 1 ? . (spaces required)
    • Single-char variables         • Multi-char variables (abc)
    • Fixed operators               • Extensible operators (/sin, **)
    • Direct dispatch               • Map lookups
    • Assembly jumps                • Function handles
    
    PARSING RULES:
    ==============
    SPACES CRITICAL: Separate operators from operands
    NO SPACES OK: Inside numbers (123), hex (#FF), strings (`hello`)
    LOOKAHEAD: For **, ?!, /commands
    PRECEDENCE: 
      1. Check strings (`...`)
      2. Check user definitions (colon_defs)  
      3. Check built-ins (dict)
      4. Check variables (a-z patterns)
      5. Check numbers
      6. Error if unknown
```

The key insight: Octave MINT is **two-phase** (tokenize then execute) while Z80 MINT is **single-phase** (direct character execution). This is why spaces are critical in Octave MINT - they define token boundaries during the tokenization phase!

///////////

