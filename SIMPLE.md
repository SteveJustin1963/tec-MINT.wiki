### What is SIMPLE?

https://github.com/crsjones/ETI-Simple/tree/main

SIMPLE (Small Interpretive MicroProcessor Language Experiment) is an extremely compact high-level language interpreter written in 1979 by Dr. Tim Hendtlass for the 8080/8085/Z80 family.  
The entire interpreter, including its tiny built-in line editor, fits in exactly 256 bytes of code (100H to 1FFH) and runs on machines with almost no RAM because the user program is stored as plain ASCII text directly after the interpreter in memory.

It was designed for people with very small microcomputers (e.g., 4 KB or less total RAM) who normally had to write everything in raw machine code. SIMPLE gives you a surprisingly usable interactive scripting language in less space than most people’s monitor “hello world” routine.

### Two Parts – Same Name

1. The 256-byte 8080 machine-language interpreter (the engine)
2. The SIMPLE language itself – the commands/statements you type and run

### Key Design Goals (all achieved)

- Whole thing ≤ 256 bytes
- Manually type-inable if you ever lose it
- Easy to read and modify the source
- Inspired by PILOT (a 1970s CAI language) but much smaller
- Single-character commands – very dense programs

### The SIMPLE Language – Statements (used inside your program)

Every statement starts with a single key letter (case-insensitive in practice).

| Key | Statement       | Meaning / Action when executed                                                                                     |
|-----|-----------------|--------------------------------------------------------------------------------------------------------------------|
| T   | Type            | T hello world<CR> → prints “hello world” (anything after T until <CR> is output)                                  |
| A   | Accept          | A → waits for one keypress from user, echoes it, stores it in “last input buffer” (register C)                    |
| M x | Match           | Mx → compares last input char with x. Sets internal YES/NO flag (register B = 0FFh for YES, 0 for NO)             |
| Y   | Yes branch      | Y → if flag=YES, execute next statement on this line; else skip rest of line                                   |
| N   | No branch       | N → if flag=NO, execute next statement on this line; else skip rest of line                                      |
| E   | End             | E → stop program, print “E”, return to command mode                                                               |
| J n | Jump            | Jn → unconditional jump to the nth “*” marker in the program (forward or backward)                                |
| S n | Subroutine call | Sn → call subroutine starting after the nth “*” marker (non-nestable, one level only)                             |
| R   | Return          | R → return from subroutine                                                                                         |
| *   | Marker          | * or 1* … 9* → marks jump/subroutine targets (up to 9)                                                            |
| P   | Print last char | P → print whatever is currently in the last-input buffer                                                          |
| K n | Keep            | Kn → copy last-input buffer into memory slot n (1–9)                                                               |
| G n | Get             | Gn → copy memory slot n (1–9) back into last-input buffer                                                          |
| L x | Load counter    | L7 → put character “7” into the built-in counter (register E)                                                     |
| I   | Increment       | I → counter = counter + 1                                                                                          |
| D   | Decrement       | D → counter = counter - 1                                                                                          |
| X   | Exchange        | X → swap counter ↔ last-input buffer (very powerful for simple math and cycling characters)                       |
| C   | Comment         | C anything → ignored during execution, but shown when listing                                                    |
| U   | User hook       | U → reserved for your own extensions (initially causes error)                                                     |

Important rules
- Multiple statements per line are allowed. Separate with space, comma, colon, etc. (anything ASCII < 'A' except reserved chars)
- T statement must be the last on its line
- C comment skips the rest of the line
- Y/N after a failed test skip to the next line – perfect for multi-choice chains

### Built-in Tiny Line Editor – Commands (typed when not running a program)

You type these single characters directly; everything else goes into your program.

| Char | Command               | Action                                                                                 |
|------|-----------------------|----------------------------------------------------------------------------------------|
| #    | Home                  | Move entry pointer to start of program                                                 |
| &    | List next line        | Display the next line of program and advance pointer                                   |
| %    | Replace / Delete line | After &’s to reach a line, type new line ended with % instead of <CR> to replace it; just % alone deletes the line |
| $    | Run                   | Start executing program from current pointer position (normally after # first)        |
| ← or Ctrl-H | Backspace        | Delete last character typed                                                            |
| <CR> | End line              | Finish current line                                                                    |

If you ever type a line longer than 64 chars → “?” and abort.

### Internal Special Registers (for the curious)

| Register | Purpose                                    |
|----------|--------------------------------------------|
| H L      | Pointer into user program text             |
| C        | Last character typed in response to A      |
| B        | YES/NO flag (0FFh = YES, 00h = NO)         |
| E        | General-purpose counter (0–255)            |
| 1–9      | Nine single-character storage locations    |

### How Programs Actually Look (real examples from the article)

```
T PLEASE TYPE ME A Q
A
MQ
YT THANK YOU
NT NOT A Q!
E
```

```
T TYPE ME A LETTER
A
NA,NNE,NNI,NNO,NNU
YT IS A VOWEL
NT IS NOT A VOWEL
E
```

```
1* L= ,T DO YOU WANT INSTRUCTIONS? Y OR N
A
MY ,NJ2
T WE START OFF WITH 13 MATCHES...
...
5* T I WIN - WANT ANOTHER GAME? (Y OR N)
A
MY ,YJ1
T OH WELL, BEEN NICE PLAYING YOU!
E
```

### Why It Feels So Powerful for 256 Bytes

- Single-character tokens → tiny programs
- Y/N line-skip trick → elegant multi-choice decision trees without real IF-THEN-ELSE
- X (swap) + I/D counter → you can do counting, limited math, and cycle characters up/down the alphabet
- 9 memory slots + last-input buffer → enough state for surprisingly complex games (NIM, HI-LO, spelling quizzes, etc.)

### Summary

SIMPLE is a 256-byte masterpiece that turns a bare-metal 8080/Z80 machine into an interactive scripting environment capable of quizzes, text adventures, simple games, and logic trees – all with a language that is instantly readable and modifiable.  
It proves just how much functionality you can squeeze into almost no memory when you design everything – language, editor, and interpreter – to be ruthlessly compact and elegant.

A true gem of 1970s hobbyist computing.