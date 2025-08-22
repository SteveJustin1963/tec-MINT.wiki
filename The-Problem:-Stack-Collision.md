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

