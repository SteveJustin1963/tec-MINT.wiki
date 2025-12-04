# TEC Journal Issue 2

**Date:** December 2025  
**Published by:** TEC1 Group  
**Editor:** [Your Name or AI Generated]  
**Focus:** Exploring minimalist programming languages and retro computing advancements for the TEC-1 and beyond.

---

## Table of Contents

1. [Editorial](#editorial)  
2. [Feature Article: Introducing tec-MINT – A Pint-Sized Forth-Inspired Language](#feature-article-introducing-tec-mint--a-pint-sized-forth-inspired-language)  
3. [Technical Specifications and Implementation](#technical-specifications-and-implementation)  
4. [Code Examples and Tutorials](#code-examples-and-tutorials)  
5. [Future Developments: MINT Version 3](#future-developments-mint-version-3)  
6. [Related Projects and Resources](#related-projects-and-resources)  
7. [Contributor Notes](#contributor-notes)  

---

## Editorial

Welcome to Issue 2 of the TEC Journal! Building on the foundations laid in Issue 1, this edition dives into innovative software developments for classic hardware like the TEC-1 single-board computer. We spotlight tec-MINT, a compact stack-based language designed for resource-constrained environments. Drawing from the rich content in the tec-MINT repository by SteveJustin1963, we explore how this Forth-like language enables rapid prototyping and efficient execution on vintage systems. As we approach 2026, retro computing continues to inspire modern embedded designs – let's code on!

---

## Feature Article: Introducing tec-MINT – A Pint-Sized Forth-Inspired Language

tec-MINT is a minimalistic, stack-based programming language inspired by Forth, engineered to fit within a mere 2k ROM. Tailored for the TEC-1 prototype computer and its variants (A, B, C, D, G, and SCC), it prioritizes speed, simplicity, and low-resource usage. Running at 1 MIPS on a 4 MHz system, tec-MINT achieves impressive performance: 2,000–10,000 MINT words per second.

### Key Features
- **Immediate Execution:** No compilation required – write, test, and refine code on the fly.
- **Stack-Based Architecture:** Efficient for rapid prototyping and modification.
- **Hardware Compatibility:** Optimized for Z80-based systems; tested on emulators like asm80 (up to 16 MHz) and native TEC-1 hardware.
- **MINT-Octave Extension:** A Linux-based variant adding floating-point arithmetic, integer/floating-point modes, and a built-in debugger.
- **Tools Integration:** Includes `autotyper.py` for automated input in emulators and support for EEPROM programming.

tec-MINT embodies interactive development: define functions with delimiters like `:A ... ;` or `:B ... ;`, and integrate them dynamically. It's perfect for hobbyists reviving 8-bit systems or educators teaching stack-based paradigms.

---

## Technical Specifications and Implementation

### System Requirements
- **ROM/RAM Configuration:** Starts at $0000 ROM (2k) and $0800 RAM (up to 14k for TEC-1D).
- **Buffer Size:** Adjustable Text Input Buffer (TIB) up to $800 for larger code entries.
- **Serial Communication:** Bit-banged at 4800 baud on a 4 MHz clock.
- **Memory Management:** Heap for arrays and strings; stack limited to 16-bit integers and pointers.

### Floating-Point Support (Planned)
tec-MINT aims to incorporate IEEE 754-compliant 32-bit floating-point numbers:
- **Structure:** 1-bit sign, 8-bit exponent (bias 127), 23-bit mantissa.
- **Storage:** Heap-allocated variables for complex data types.

### Advanced Features
- **Interrupts:** Handled via `/INT :F`.
- **ASM Integration:** Enhanced call/return mechanisms.
- **SPI Master:** For hardware interfacing.
- **Performance:** High-speed execution on low-power setups, with future CUDA acceleration potential.

Example Assembly Constants (from `constants.asm`):
```
LOADER EQU 0
BITBANG EQU 0
ROMSTART    EQU $0000
RAMSTART    EQU $0800
ROMSIZE     EQU $0800  ; 2k ROM
RAMSIZE     EQU $4000  ; 14k RAM
TIBSIZE     EQU $800
```

---

## Code Examples and Tutorials

### Basic LED Light Chaser
From the repository's `8-LED-light-chaser.md`:
- Demonstrates simple loop control for LED sequencing on TEC-1 hardware.
- Code Snippet (MINT syntax):
  ```
  :A 8 0 DO I LED! 100 MS LOOP ;  // Chase lights across 8 LEDs with 100ms delay
  ```
- Tutorial: Load via emulator, execute immediately, and modify delays for effects.

### 4-Digit Counter
Referenced from MINT Cookbook:
- Implements a counter displaying on 7-segment displays.
- Example:
  ```
  :B 9999 0 DO I DISP! LOOP ;  // Count from 0 to 9999
  ```

### Matrix and Floating-Point Calculations (Upcoming)
- Heap-based matrices for linear algebra.
- Floating-point ops: Addition, multiplication, etc., using IEEE standards.

For hands-on, use the `code/` directory examples or videos in `pics/` for visual demos.

---

## Future Developments: MINT Version 3 (2025)

Planned enhancements maintain TEC-1D compatibility while expanding capabilities:
- **EEPROM Expansion:** Up to 6k additional address space.
- **Unified Data Handling:** Arrays and strings via heap allocation.
- **Tacit Programming:** APL-inspired features (see Tec-TACIT repo).
- **Floating-Point Full Support:** 32-bit signed operations.
- **Enhanced Interfacing:** Interrupts, ASM, and SPI.
- **Examples:** Matrix computations, advanced math libraries.

These updates position tec-MINT as a bridge between retro and modern computing, ideal for IoT prototypes or educational tools.

---

## Related Projects and Resources

- **Original MINT Source:** [github.com/orgMINT/MINT](https://github.com/orgMINT/MINT)
- **MINT Cookbook:** [github.com/tec1group/MINT-cookbook](https://github.com/tec1group/MINT-cookbook) – Recipes for counters, games, etc.
- **Monsonite MINT:** [github.com/monsonite/MINT](https://github.com/monsonite/MINT)
- **Facebook Group:** Search "mint" in [TEC-1 Group](https://www.facebook.com/groups/623556744820045)
- **Help Spreadsheet:** [Google Sheets](https://docs.google.com/spreadsheets/d/1uoJT1DG8Mu-oMqlK1f7USof6CF3R0vvWduXqJm4WmjY/)
- **ETI-Simple:** [github.com/crsjones/ETI-Simple](https://github.com/crsjones/ETI-Simple) – Related minimalist projects.
- **Wiki:** [tec-MINT Wiki](https://github.com/SteveJustin1963/tec-MINT/wiki) – Autopsy and extraction details.

Explore these for deeper dives into retro programming.

---

## Contributor Notes

This issue draws heavily from the tec-MINT repository by SteveJustin1963. Contributions welcome – submit articles on Z80 innovations, Forth variants, or hardware mods. Contact via GitHub or the TEC1 Facebook group.

**End of Issue 2**  
*Inspired by the style of TEC Journal Issue 1: Structured with clear headings, technical depth, code snippets, and resource links for an engaging, informative read.*