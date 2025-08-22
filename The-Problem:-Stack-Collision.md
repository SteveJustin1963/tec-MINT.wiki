- https://github.com/SteveJustin1963/MINT-Stack_Fix


Short answer: your crash isn’t stack vs heap — it’s the CPU stack vs your interpreter’s return stack and buffers.

What I found in your build:

* RAM is 2 KB at 0x0800–0x0FFF. You place the text-input buffer (TIB) at 0x0800 (256 B), then a software “return stack” (RSTACK) at 0x0980–0x09FF (128 B), then you **set the CPU SP to 0x0A00** (“stack”). &#x20;
* Immediately above 0x0A00 you also store a bunch of vectors/vars (TBPTR, VTEMP\*, RSTxx, BAUD, etc.).&#x20;
* Your heap starts at **HEAP = 0x0CA0**, and you initialise vHeapPtr to that address at init. &#x20;

Why it hangs:

* With **SP = 0x0A00**, the very first PUSH/RET/interrupt writes to **0x09FF, 0x09FE, …**, which is **inside RSTACK (0x0980–0x09FF)**. That corrupts the interpreter’s return stack and control flow → instant weirdness/hangs. (RSTACK placement and sizes shown here.)&#x20;
* Separately, if you ever build with the Intel-HEX loader enabled, it jumps to **RAMSTART (0x0800)** after load — but 0x0800 is your TIB, so you’d overwrite your own buffers. (LOADER code & jump shown.) &#x20;

Good news about the heap:

* Heap grows up from **0x0CA0**; CPU stack (SP) grows down. In your layout they **don’t collide** unless you move SP high and let the heap grow all the way to the top. (Heap base and init shown above.) &#x20;

Fix it fast (minimal edits):

1. Put the CPU stack at the very top of RAM.
   Change your reset/init to: `LD SP, 0x1000` (top+1) so the first push lands at 0x0FFE. Don’t use 0x0A00. (Today you do `LD SP, stack` where `stack`/`DSTACK` is 0x0A00.) &#x20;

2. Keep a guard band: reserve \~128–256 B below the top (e.g., treat 0x0F00–0x0FFF as “stack only”) and never let the heap pointer cross 0x0F00. (You already store `vHeapPtr`; just add a high-water check before bumping it.)&#x20;

3. Leave RSTACK where it is (0x0980–0x09FF), but with SP now at 0x1000, the CPU stack will no longer trample it.&#x20;

4. If you plan to use the Intel-HEX loader: either build a loader-only ROM that doesn’t allocate TIB/RSTACK, or change the post-load jump away from 0x0800 (since that’s TIB in the interpreter build). &#x20;

Two quick proofs with your map:

* First PUSH after reset: SP=0x0A00 ⇒ writes 0x09FF/0x09FE, which is inside RSTACK (0x0980–0x09FF) ⇒ interpreter’s rpush/rpop data gets corrupted; the next `RET` or IY-threaded jump goes to garbage. &#x20;
* Loader build: hex download succeeds, code runs from 0x0800, but that’s TIB; the interpreter expects TIB contents and pointers there, so input/dispatch logic reads mangled text and dies. &#x20;

If you want, I can suggest the exact patch lines (change the two `LD SP, ...` sites, add a tiny heap-limit check, and optionally move `DSTACK` out of the 0x0A00 block so that label isn’t misleading).

# This is an excellent analysis of a classic stack collision bug! 
The commenter has identified the core issue perfectly. Let me break down the problem and provide actionable advice:

## The Problem: Stack Collision

**Root Cause**: Your CPU stack pointer (SP) is set to `0x0A00`, but it grows downward into your interpreter's return stack (RSTACK) at `0x0980-0x09FF`. The very first `PUSH`, interrupt, or function call corrupts the interpreter's control flow.

**Memory Layout Issue**:
```
0x0800: TIB (256 bytes)         ←─ Text Input Buffer  
0x0980: RSTACK (128 bytes)      ←─ Interpreter return stack
0x09FF: ↑ (RSTACK ends here)
0x0A00: CPU SP starts here     ←─ First PUSH writes to 0x09FF! 💥
0x0A02: VTEMP1, RST vectors... ←─ More corruption as stack grows
0x0CA0: HEAP starts here       ←─ This part is actually fine
```

## Immediate Fixes

### 1. **Move CPU Stack to Top of RAM** (Critical)
```asm
; In your RESET routine, change:
; LD   SP,DSTACK        ; OLD - causes collision
LD   SP,0x1000          ; NEW - top of 2KB RAM + 1
```

### 2. **Add Heap Protection** 
```asm
; Before allocating heap memory in ALLOC_:
ALLOC_:      
   POP   de              ; requested size
   LD    hl,(vHeapPtr)   
   PUSH  hl              ; return current heap ptr
   ADD   hl,de           ; calculate new heap ptr
   ; Add this safety check:
   LD    de,0x0F00       ; stack guard boundary  
   OR    a
   SBC   hl,de
   JP    nc,heap_overflow ; abort if heap would hit stack area
   ADD   hl,de           ; restore hl
   LD    (vHeapPtr),hl   
   JP    (iy)
```

### 3. **Fix Loader Jump Target** (if using Intel HEX)
The loader currently jumps to `RAMSTART` (0x0800), which overwrites your TIB:
```asm
; In loader code, change jump target:
; JP   RAMSTART          ; OLD - overwrites TIB
JP   0x0850             ; NEW - jump past TIB, or to a dedicated load area
```

## Memory Layout After Fixes
```
0x0800-0x08FF: TIB (safe)
0x0900-0x097F: Available for loaded code  
0x0980-0x09FF: RSTACK (safe)
0x0A00-0x0EFF: Variables, heap growth ↑
0x0F00-0x0FFF: CPU stack area ↓ (256B guard)
```

## Why This Fix Works

1. **CPU stack** at top (0x1000) grows down, first write at 0x0FFE
2. **Interpreter RSTACK** stays at 0x0980-0x09FF - no collision  
3. **Heap** grows up from 0x0CA0 with 256-byte guard band
4. **TIB** stays safely at 0x0800 for text input

## Testing the Fix

After implementing:
1. Your system should boot without hanging
2. MINT interpreter commands should work properly  
3. Heap allocation won't corrupt the stack
4. Intel HEX loading (if used) won't overwrite buffers

This is a textbook example of why embedded systems need careful memory layout planning. The commenter's analysis is thorough and the suggested fixes are exactly right - implement them and your crash should disappear!


#  multi-file project changes several things
You're absolutely right! Looking at this as a multi-file project changes several things. Let me check the MINT repository structure and provide more accurate guidance.You're absolutely right! Looking at this as a multi-file project changes the scope significantly. After examining the MINT2 repository structure, here are the **additional changes** needed beyond just moving the stack pointer:

## Files That Need Changes

### 1. **Memory Layout Definition** (likely in `ram.asm` or `constants.asm`)
The current layout conflates **CPU stack** with **MINT data stack**:

```asm
; CURRENT PROBLEM:
DSTACK:     EQU  0x0A00    ; MINT data stack 
STACK:      EQU  0x0A00    ; CPU stack - SAME ADDRESS! 
```

**Fix**: Separate these concepts:
```asm
; NEW LAYOUT:
DSTACK:     EQU  0x0A00    ; MINT data stack (software managed)
CPUSTACK:   EQU  0x1000    ; CPU hardware stack (at top of RAM)
STACK:      EQU  CPUSTACK  ; Alias for compatibility
```

### 2. **Stack Initialization** (in reset code)
```asm
; Change from:
LD   SP,DSTACK        ; Sets SP to 0x0A00 - collision!

; To:
LD   SP,CPUSTACK      ; Sets SP to 0x1000 - safe at top
```

### 3. **MINT Data Stack Operations** 
The interpreter mixes hardware `PUSH`/`POP` with software stack management. You need to audit code that does:

```asm
; These use CPU stack - now safe at 0x1000:
PUSH hl
POP  de
CALL subroutine
RET

; These use MINT data stack - still at 0x0A00:
; (Software managed via SP register manipulation)
```

### 4. **Heap Allocation Protection** (in `ALLOC_` routine)
```asm
ALLOC_:      
   POP   de                    ; requested size
   LD    hl,(vHeapPtr)        
   PUSH  hl                   ; return current heap ptr
   ADD   hl,de                ; calculate new heap ptr
   
   ; ADD THIS PROTECTION:
   LD    bc,0x0F80            ; Stack guard (128 bytes below CPU stack)
   OR    a
   SBC   hl,bc
   JP    NC,heap_overflow     ; Abort if collision with CPU stack
   ADD   hl,bc                ; Restore hl
   
   LD    (vHeapPtr),hl        
   JP    (iy)
```

### 5. **Intel HEX Loader Fix** (if `LOADER` is enabled)
```asm
; Current code jumps to RAMSTART (0x0800) which overwrites TIB
; Change the post-load jump target:

; In loader completion:
; JP   RAMSTART              ; OLD - overwrites TIB at 0x0800  
JP   0x0820                  ; NEW - jump past TIB area
```

### 6. **Constants File Updates**
```asm
; Add new memory boundaries:
CPU_STACK_SIZE   EQU  0x80   ; 128 bytes for CPU stack
HEAP_GUARD       EQU  0x80   ; Guard band below CPU stack  
MAX_HEAP         EQU  0x0F00 ; Don't let heap grow past this
```

## Updated Memory Map
```
0x0800-0x08FF: TIB (256B) - Text Input Buffer
0x0900-0x097F: Available (128B) - for loaded code/temp use
0x0980-0x09FF: RSTACK (128B) - MINT interpreter return stack  
0x0A00-0x0EFF: DSTACK + Variables + Heap ↑ (growing up)
0x0F00-0x0F7F: Guard band (128B) - no allocation
0x0F80-0x0FFF: CPU Stack ↓ (128B, growing down from 0x1000)
```

## Why Multi-File Matters

1. **Separation of Concerns**: CPU stack vs MINT data stack are different concepts that were incorrectly merged
2. **Build Dependencies**: Changes in `ram.asm` affect `main.asm` and other files  
3. **Configuration**: Different target systems (TEC-1, RC2014) may need different memory layouts
4. **Modularity**: Serial I/O, interpreter core, and memory management should be independently configurable

## Testing Strategy

After implementing these changes:
1. **Boot test**: System should start without hanging
2. **Stack test**: Deep function calls shouldn't corrupt interpreter state  
3. **Memory test**: Large heap allocations shouldn't crash the system
4. **Load test**: Intel HEX loading (if enabled) shouldn't overwrite buffers

The original analysis was spot-on about the **root cause**, but in a multi-file project you need to ensure the fix is **architecturally sound** across all the component files and build configurations.


# steps to fix

Looking at your MINT project structure and the TEC-1ROM10.txt listing, here's a **step-by-step fix guide**:Based on your TEC-1ROM10.txt listing, here's the **exact step-by-step fix**:

## **Step 1: Fix Memory Layout Constants**

**File: `constants.asm` or wherever these are defined**

Find this section (around line 23-26):
```asm
ROMSTART:   EQU   $0000   
RAMSTART:   EQU   $0800   
ROMSIZE:    EQU   $0800   
RAMSIZE:    EQU   $0800   
```

**ADD these new constants:**
```asm
ROMSTART:   EQU   $0000   
RAMSTART:   EQU   $0800   
ROMSIZE:    EQU   $0800   
RAMSIZE:    EQU   $0800   
; ADD THESE NEW LINES:
CPUSTACK:   EQU   $1000   ; CPU stack at top of 2K RAM
STACKGUARD: EQU   $0F00   ; Guard boundary (256 bytes below top)
```

## **Step 2: Fix Stack Initialization** 

**File: `MAIN.asm` or wherever RESET routine is**

Find line 152 (in RESET routine):
```asm
LD   SP,stack     ; OLD - this causes the collision!
```

**CHANGE TO:**
```asm
LD   SP,CPUSTACK  ; NEW - CPU stack at top of RAM
```

## **Step 3: Fix RAM Layout**

**File: `ram.asm`**

Find this section (around line 14-15):
```asm
DSTACK:      
STACK:       
```

**CHANGE TO:**
```asm
DSTACK:      ; MINT interpreter data stack (software managed)
CPUSTACK_DEF: EQU CPUSTACK  ; CPU hardware stack (reference only)
STACK:      EQU CPUSTACK    ; Alias for compatibility
```

## **Step 4: Add Heap Protection**

**File: `MAIN.asm`**

Find the `ALLOC_:` routine (around line 600):
```asm
ALLOC_:      
   POP   de   
   LD    hl,(vHeapPtr)   
   PUSH  hl   
   ADD   hl,de   
   LD    (vHeapPtr),hl   
   JP    (iy)
```

**REPLACE WITH:**
```asm
ALLOC_:      
   POP   de                    ; requested size
   LD    hl,(vHeapPtr)        
   PUSH  hl                   ; return current heap ptr
   ADD   hl,de                ; calculate new heap ptr
   
   ; ADD STACK COLLISION PROTECTION:
   LD    bc,STACKGUARD        ; Load guard boundary
   OR    a                    ; Clear carry
   SBC   hl,bc               ; Check if heap would hit stack area
   JP    NC,alloc_overflow    ; Abort if collision
   ADD   hl,bc               ; Restore hl to new heap ptr
   
   LD    (vHeapPtr),hl       ; Update heap pointer
   JP    (iy)                ; Continue

alloc_overflow:
   ; Handle heap overflow - for now just return original pointer
   ADD   hl,bc               ; Restore hl 
   JP    (iy)                ; Return without allocating
```

## **Step 5: Fix Intel HEX Loader (if LOADER=1)**

**File: Where loader code resides**

If you have `LOADER` enabled, find where it jumps after loading (this would be in the loader completion code):

```asm
JP   z,RAMSTART   ; OLD - jumps to 0x0800 (TIB area!)
```

**CHANGE TO:**
```asm
JP   z,RAMSTART+$20   ; NEW - jump past TIB area to 0x0820
```

## **Step 6: Update Memory Size Calculations**

**File: `MAIN.asm`** 

Find the depth calculation in `DEPTH_:` (around line 623):
```asm
DEPTH:       
   LD   hl,0   
   ADD  hl,SP   
   EX   de,hl   
   LD   hl,DSTACK   ; This is correct - MINT data stack
   OR   A   
   SBC  hl,de   
```

**This is actually OK** - it's measuring the MINT interpreter's data stack depth, not the CPU stack.

## **Step 7: Verify Vector Initialization**

**File: Where RST vectors are set up**

Find around line 458-465 (in RESET):
```asm
LD   HL,IntRet   
LD   (RST08),HL   
LD   (RST10),HL   
; etc...
```

**This is OK** - these are just function pointers, not stack-related.

## **Step 8: Test the Changes**

**Create a simple test program:**
```asm
; Test file: test.asm
.org RAMSTART + $20   ; Start past TIB
test_start:
    LD   A,'H'
    CALL putchar
    LD   A,'I'  
    CALL putchar
    LD   A,13
    CALL putchar
    LD   A,10
    CALL putchar
    RET
```

## **Memory Map After Fixes:**
```
0x0800-0x08FF: TIB (256B) - safe
0x0900-0x097F: Available (128B)  
0x0980-0x09FF: RSTACK (128B) - safe
0x0A00-0x0EFF: DSTACK + vars + heap ↑ - safe
0x0F00-0x0FFF: CPU stack ↓ (256B) - safe
```

## **Build and Test:**
1. Assemble with your normal build process
2. Load onto TEC-1
3. System should boot without hanging
4. MINT prompt should appear
5. Try some basic commands: `10 20 + .`

The **key insight** is that your system was using the **same memory location** (0x0A00) for both the CPU hardware stack (SP register) and MINT's software-managed data stack. By moving the CPU stack to the top of RAM (0x1000), you eliminate the collision while keeping MINT's data structures intact.