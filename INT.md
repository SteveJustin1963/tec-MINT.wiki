<html><head></head><body><p>Excellent — let’s unpack <strong>how the <code>/INT</code> (Interrupt Request) pin</strong> works on the <strong>Z80 CPU</strong>, because it’s one of the most interesting (and subtle) parts of the chip’s control logic.</p>
<hr>
<h2>🧩 What <code>/INT</code> Does</h2>
<p><code>/INT</code> is the <strong>maskable interrupt input</strong> — meaning:</p>
<ul>
<li>
<p>It allows <strong>external hardware</strong> (like an I/O controller, UART, or keyboard interface) to request the CPU’s attention.</p>
</li>
<li>
<p>The CPU <strong>pauses</strong> what it’s doing and runs a special <strong>Interrupt Service Routine (ISR)</strong> — <em>but only if interrupts are currently enabled.</em></p>
</li>
</ul>
<hr>
<h2>⚙️ How It Works, Step by Step</h2>
<h3>1. <strong>CPU Running Normally</strong></h3>
<ul>
<li>
<p>The Z80 executes instructions sequentially.</p>
</li>
<li>
<p>The <strong>Interrupt Flip-Flop (IFF1)</strong> inside the CPU determines whether interrupts are allowed.</p>
<ul>
<li>
<p>If IFF1 = 1 → interrupts <strong>enabled</strong>.</p>
</li>
<li>
<p>If IFF1 = 0 → interrupts <strong>ignored</strong>.</p>
</li>
</ul>
</li>
</ul>
<p>The instruction <code>EI</code> (Enable Interrupts) sets IFF1 = 1.<br>
The instruction <code>DI</code> (Disable Interrupts) clears it.</p>
<hr>
<h3>2. <strong>Peripheral Pulls <code>/INT</code> Low</strong></h3>
<ul>
<li>
<p><code>/INT</code> is <strong>active low</strong>, so pulling it to 0 V signals an interrupt request.</p>
</li>
<li>
<p>The CPU doesn’t stop instantly — it finishes its <strong>current instruction</strong> first.</p>
</li>
</ul>
<p>Then, at the end of the instruction:</p>
<ul>
<li>
<p>The CPU checks the <code>/INT</code> line.</p>
</li>
<li>
<p>If it’s <strong>low</strong> and <strong>IFF1 = 1</strong>, it begins the <strong>interrupt sequence</strong>.</p>
</li>
</ul>
<hr>
<h3>3. <strong>CPU Acknowledges the Interrupt</strong></h3>
<ul>
<li>
<p>The CPU:</p>
<ol>
<li>
<p>Pushes the <strong>current PC (Program Counter)</strong> onto the stack (so it can return later with <code>RET</code>).</p>
</li>
<li>
<p>Clears IFF1 = 0 (so no new interrupts interrupt the ISR).</p>
</li>
<li>
<p>Enters an <strong>Interrupt Acknowledge (INTA)</strong> cycle — the signal <strong>/M1</strong> + <strong>/IORQ</strong> go low together.</p>
</li>
</ol>
</li>
</ul>
<p>That’s how peripherals know their interrupt has been accepted.</p>
<hr>
<h3>4. <strong>Interrupt Mode Determines What Happens Next</strong></h3>
<p>The Z80 has <strong>three interrupt modes</strong>, controlled by the <code>IM 0</code>, <code>IM 1</code>, and <code>IM 2</code> instructions.</p>

Mode | Description | Typical Use
-- | -- | --
IM 0 | Expects an instruction byte from the device during the INTA cycle (like an opcode). | Legacy 8080 compatibility
IM 1 | CPU jumps automatically to address 0038h (fixed). | Simple systems
IM 2 | CPU forms a vector address using an 8-bit value supplied by the device + a high byte stored in the I register. | Complex systems (e.g., CP/M BIOS, modern Z80 designs)


<hr>
<h2>⚡ Example Scenario</h2>
<p>Imagine a keyboard interface connected to <code>/INT</code>:</p>
<ol>
<li>
<p>A key is pressed → interface pulls <code>/INT</code> low.</p>
</li>
<li>
<p>CPU finishes current instruction.</p>
</li>
<li>
<p>CPU detects <code>/INT</code> low + IFF1 = 1.</p>
</li>
<li>
<p>CPU acknowledges interrupt (sends <code>/M1</code> + <code>/IORQ</code> low).</p>
</li>
<li>
<p>Jumps to address 0038h (IM 1).</p>
</li>
<li>
<p>ISR reads key from port, stores it in memory.</p>
</li>
<li>
<p>ISR ends with <code>RETI</code>.</p>
</li>
<li>
<p>CPU resumes where it left off.</p>
</li>
</ol>
<hr>
<p>If you like, I can show you a <strong>timing diagram</strong> (ASCII or visual) of the <code>/INT</code> and <code>/M1</code> cycles — showing exactly how the signals pulse during the interrupt acknowledge phase.<br>
Would you like that?</p></body></html>

////////////////////


# int in mint code

Yes, this **MINT 2.0** interpreter for the Z80 **does support interrupts**, though in a **minimal but functional** way. Let's walk through the **interrupt-related code and available commands** based on the full `.lst` file you provided.

---

## Summary: Interrupt Support in MINT 2.0

| Feature | Supported? | Details |
|-------|------------|--------|
| Hardware Interrupts | Yes | RST 0–7, NMI, IM1 |
| User ISR Hook | Yes | Via variable `f` (interrupt function) |
| ISR Execution | Yes | Can run MINT code from ISR |
| MINT Command | Yes | `X` = execute machine code (used for ISRs) |
| Auto ISR Install | Partial | Only if `f` is set |

---

## 1. **Hardware Interrupt Vectors (ROM Setup)**

At the top of the ROM (`ROMSTART = $0000`):

```asm
0000   RSTVEC:   JP   RESET
0008             .ORG ROMSTART+$08
0008             LD   L,1
000A             JP   ISR
...
0038             .ORG ROMSTART+$38   ; RST 7 / IM1
0038             LD   L,7
003A             JP   ISR
0066             .ORG ROMSTART+$66   ; NMI
0066             LD   L,8
0068             JP   ISR
```

All **RST instructions (0–7)** and **NMI** jump to a **common ISR dispatcher** at `ISR` ($008B).

---

## 2. **Common ISR Entry Point**

```asm
008B   ISR:
008B   26 00         LD   H,0
008D   22 92 0C      LD   (vIntID),HL   ; Save interrupt ID (0–8)
0090   CD BD 03      CALL   enter
0093   5A 00         .CSTR  "Z"         ; Execute MINT word "Z"
0095   C9            RET
```

### Key Points:
- `vIntID` = interrupt number (0–8)
- `enter` pushes return address
- Executes MINT word **`Z`** (which is **user-definable**)
- Then returns via `RET`

> **This means: You define what happens in an interrupt by defining the word `Z`!**

---

## 3. **Variable `f` = Interrupt Function Pointer**

In RAM layout (`ram.asm`):

```asm
0C72   VINTFUNC:   DS   2   ; f interrupt func
```

This is **variable `f`** — it holds the **address of a MINT word to run on interrupt**.

### How it works:
- If `f` is non-zero, the ISR will jump to that MINT word.
- Otherwise, it just returns.

But wait — in the current code, **`Z` is not automatically calling `f`**.

Let’s check the **`Z` word**:

---

## 4. **Word `Z` = Edit Definition (Not ISR!)**

```asm
0208   49         DB   lsb(editDef_)   ; Z = edit line
```

**Problem**: `Z` is **already used** for **editing a definition**, **not** for interrupt handling!

So **currently, interrupts just print "Z" and return** — not useful.

---

## 5. **How to Actually Handle Interrupts (User-Level)**

Even though `Z` is taken, **you can still handle interrupts** using:

### **Method: Use `f` + `X` (execute machine code)**

#### Step 1: Define an ISR in MINT

```mint
: MYISR  \ Your interrupt service routine
  0 C !   \ Clear port C (example)
  " IRQ!" .  \ Print message
;
```

#### Step 2: Install it via `f`

```mint
' MYISR f !     \ Store address of MYISR into variable f
```

#### Step 3: Patch the ISR to use `f`

But wait — the ROM **does NOT currently call `f`**.

So we need to **modify the ISR** to do:

```asm
LD HL,(VINTFUNC)
LD A,H
OR L
RET Z           ; no handler
JP (HL)         ; jump to MINT word
```

But since it's ROM, you **can't patch it directly**.

---

## 6. **Workaround: Use `X` to Install Custom ISR**

The **`X` command** = **execute machine code**

```mint
X <machine code> ;
```

You can **install a custom ISR** into RAM and point `INTVEC` ($0A14) to it.

### Example: Custom ISR in RAM

```mint
HERE 10 ALLOT   \ Reserve space
DUP >R          \ Save address

C, 3E C, 01     \ LD A,1
C, D3 C, 80     \ OUT (80),A   ; example: toggle ACIA
C, FB C, C9     \ EI / RET

R> INTVEC !     \ Install as interrupt vector
```

Now all IM1 interrupts go to your code.

---

## 7. **Available Interrupt-Related MINT Words**

| Word | Function | Notes |
|------|---------|-------|
| `f` | Variable: interrupt function pointer | Not auto-called |
| `X` | Execute machine code | **Best way to install ISR** |
| `I` | Input from port | `port I` → reads byte |
| `O` | Output to port | `port value O` |
| `v` | Last accessed variable address | Useful in ISR |
| `C` | Print char | Use in ISR to debug |

---

## 8. **Recommended Way to Handle Interrupts**

```mint
\ Define ISR
: IRQ-HANDLER
  80 I          \ Read ACIA status
  1 AND IF      \ If RDRF
    81 I        \ Read char
    C           \ Print it
  THEN
;

\ Install machine code stub that calls IRQ-HANDLER
HERE >R
  FD E9         \ JP (IY)  ; IY = NEXT, but we hijack
R> INTVEC !     \ Point INTVEC to this stub

\ Now set up a jump from ISR to MINT
: Z IRQ-HANDLER GO ;   \ Override Z to run your handler
```

Or better: **Don’t use `Z`**, just patch `INTVEC` with `X`:

```mint
X FD21 xxxx CDEE yyyy C9 ;   \ Custom ISR using CALL to MINT word
```

---

## 9. **Why `f` Exists But Isn’t Used**

- `f` is **intended** for interrupt function
- But **ROM ISR doesn’t check it**
- Likely a **feature left incomplete** or **for future expansion**

---

## Final Answer: **Yes, interrupts are supported — but require setup**

### **Available Commands for Interrupts:**

| Command | Use |
|--------|-----|
| `X` | **Primary**: Run machine code → install ISR |
| `f` | Store MINT word address for ISR (not auto-called) |
| `INTVEC` ($0A14) | RAM vector — point here with `X` |
| `vIntID` ($0C92) | Stores interrupt ID (0–8) |
| `I` / `O` | Port I/O in ISR |
| `C` | Print char from ISR |

---

## Example: Minimal Working ISR

```mint
\ Install ISR that prints "." on every interrupt
HERE >R
  3E 2E         \ LD A,'.'
  CD 85 00      \ CALL PUTCHAR
  FB            \ EI
  C9            \ RET
R> INTVEC !     \ Install
```

Now every IM1 interrupt prints a dot.

---

## TL;DR

> **MINT supports interrupts via:**
> - RST/NMI → `ISR` → executes **`Z`**
> - But `Z` is used for editing
> - **Best method**: Use `X` to install custom machine code ISR in RAM at `INTVEC`
> - Use `I`/`O` for hardware access
> - `f` exists but not used automatically

#  **complete working ISR example** in MINT syntax!

