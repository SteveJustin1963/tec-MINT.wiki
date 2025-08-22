# The MINT Manual - Complete Guide

## Overview
MINT is a minimalist character-based interpreter designed for fast performance, readability, and ease of use on resource-constrained systems like the TEC-1 computer.

## Core Principles
- **Error Sensitivity**: Any logical or syntax error corrupts MINT's ability to accept further code
- **Perfect Input Required**: All input must be error-free for code to run correctly
- **Byte-code Interpreter**: All instructions are 1 byte long using printable ASCII characters
- **Buffer Limitations**: Lines cannot exceed 256 bytes in length
- **Memory Constraints**: Only 2KB RAM in base system

## Basic Interaction
- **Prompt**: `> ` indicates ready to accept input
- **Input**: Commands followed by CRLF (Enter key)
- **Upload**: When uploading code, `>` should echo back after each function

## Data Types and Limits
- **Integers**: 16-bit signed (-32,768 to 32,767)
- **Hexadecimal**: 16-bit unsigned (#0000 to #FFFF)
- **Variables**: Single lowercase letters (a-z) only
- **Functions**: Single uppercase letters (A-Z) only
- **Reserved**: Z is reserved for interrupt handlers

## Reverse Polish Notation (RPN)
MINT uses RPN where operators follow their operands:
```mint
> 10 20 + .    // 10 + 20 = 30
30
>
```

## Number Systems

### Decimal Numbers
- Signed 16-bit integers: -32,768 to 32,767
- Example: `12345`, `-786`
- Negation: Use `-1 *` (e.g., `5 -1 * .` prints -5)

### Hexadecimal Numbers
- Unsigned 16-bit: #0000 to #FFFF
- Always prefixed with `#`
- Examples: `#1F3A`, `#FF` (displays as 00FF)
- No signed representation in hex mode

### Overflow Handling
```mint
> 0 /c! 0 /r!           // Clear carry and remainder
> #FFFF 1 + ,           // Add 1 to max value
0000                    // Result wraps to 0
> /c .                  // Check carry flag
1                       // Carry occurred
>
```

## Input/Output Operations

### Printing Numbers
- `.` prints decimal numbers
- `,` prints hexadecimal numbers
- `/C` prints ASCII character from number
- `/N` prints newline (CRLF)

### Printing Text
```mint
> `Hello World` /N      // Print literal text with newline
Hello World
>
```

### Keyboard Input
```mint
> /K                    // Read one character
A                       // User types 'A'
> .                     // Print ASCII value
65                      // ASCII value of 'A'
>
```

## Stack Operations

| Operator | Description | Effect |
|----------|-------------|---------|
| `"` | Duplicate top | n -- n n |
| `'` | Drop top | n -- |
| `$` | Swap top two | n m -- m n |
| `%` | Over (copy 2nd to top) | n m -- n m n |

### Examples
```mint
> 10 " . .              // Duplicate and print twice
10 10
> 20 30 ' .             // Drop 30, print 20
20
> 40 50 $ . .           // Swap and print both
50 40
> 60 70 % . . .         // Over operation
70 60 70
>
```

## Arithmetic Operations

### Basic Math
```mint
> 10 20 + .             // Addition
30
> 10 20 - .             // Subtraction  
-10
> 5 4 * .               // Multiplication
20
> 20 4 / .              // Division
5
> /r .                  // Remainder from division
0
>
```

### Overflow Detection
- Addition/Subtraction: Overflow stored in `/c` (carry)
- Multiplication: Overflow stored in `/r` (remainder)
- Division: Remainder stored in `/r`

## Logical Operations

### Comparison Operators
- `=` Equal to
- `>` Greater than  
- `<` Less than
- Returns `/T` (-1) for true, `/F` (0) for false

```mint
> 5 3 > .               // 5 > 3?
-1                      // True (-1)
> 5 5 = .               // 5 = 5?
-1                      // True (-1)
> 5 8 < .               // 5 < 8?
-1                      // True (-1)
>
```

### Bitwise Operations
```mint
> #0F #F0 & ,           // Bitwise AND
0000
> #0F #F0 | ,           // Bitwise OR  
00FF
> #0F #F0 ^ ,           // Bitwise XOR
00FF
> #0001 { ,             // Shift left
0002
> #0002 } ,             // Shift right
0001
>
```

## Variables

### Assignment and Access
```mint
> 100 x !               // Assign 100 to variable x
> x .                   // Access variable x
100
> x 50 + y !            // Assign x + 50 to variable y
> y .
150
>
```

**Important**: Variables must be saved with `!` - you cannot use `!` alone.

### Variable Rules
- Only single lowercase letters (a-z)
- Must use space after variable name
- Assignment requires `!` operator
- Access by referencing letter directly

## Arrays

### Basic Array Creation
```mint
> [1 2 3 4 5] a!        // Create array and store reference
> a 0? .                // Access element at index 0
1
> a 2? .                // Access element at index 2  
3
>
```

### Array Properties
```mint
> [1 2 3 4 5] /S .      // Get array size
5
>
```

### Updating Array Elements
```mint
> [1 2 3] a!            // Create array
> 99 a 1?!              // Set element 1 to 99
> a 1? .                // Verify change
99
>
```

### Byte Arrays
```mint
> \[1 2 3] a!          // Create byte array
> a 1\? .               // Access byte element
2
> \]                    // Exit byte mode
>
```

### Nested Arrays
```mint
> [1 2 3] b!            // Create inner array
> [10 b 30] a!          // Create array containing another array
> a 1? 2? .             // Access element 2 of inner array
3
>
```

## Loops

### Counted Loops
```mint
> 5(`x`)                // Print 'x' 5 times
xxxxx
> 10(/i .)              // Print loop counter 0-9
0123456789
>
```

### Loop Counters
- `/i` - Inner loop counter (0 to n-1)
- `/j` - Outer loop counter for nested loops

```mint
> 3(3(`*`))             // Nested loops
*********
> 2(2(/i /j + .))       // Sum of loop counters
0123
>
```

### Conditional Loops  
```mint
> 0 t!                  // Initialize counter
> /U(                   // Unlimited loop
    t 1 + t!            // Increment counter
    t .                 // Print counter
    t 5 = /W            // Exit when t = 5
  )
12345
>
```

### Break Conditions
- `/U` - Unlimited loop constant
- `/W` - While (continues if true, breaks if false)
- `/F` - False constant (0)
- `/T` - True constant (-1)

## Conditional Execution

### If-Then-Else Structure
```mint
> 10 x! 20 y!
> x y > (`x is greater`) /E (`y is greater`)
y is greater
>
```

### Boolean Operations
```mint
> 18 age!
> age 17 > (`can vote`) /E (`cannot vote`)
can vote
>
```

**Important**: `/E` must have space before it and proper parentheses around else block.

## Functions

### Function Definition
```mint
> :A `Hello World` ;    // Define function A (no space after :)
> A                     // Call function A
Hello World
>
```

### Function with Parameters
```mint
> :B " * ;              // Square function: duplicate and multiply
> 5 B .                 // Square 5
25
>
```

### Multi-Parameter Functions
```mint
> :C + . ;              // Add and print function
> 10 20 C               // Add 10 and 20
30
>
```

### Function Rules
- Use `:` followed immediately by uppercase letter (no space)
- End with `;`
- Can contain any valid MINT code
- Call by referencing the letter

## Memory Management

### Memory Allocation
```mint
> 100 /A a!             // Allocate 100 bytes
> 50 a 10/?             // Read byte at offset 10
> 75 a 10/? /!          // Write 75 to offset 10
>
```

### System Variables
- `/c` - Carry flag from arithmetic
- `/r` - Remainder/overflow from operations  
- `/h` - Heap pointer
- `/i` - Inner loop counter
- `/j` - Outer loop counter
- `/s` - Stack start address

## Error Prevention

### Common Mistakes
1. **Inline Comments**: Never use comments on same line as code
```mint
// WRONG:
:A 10 . ; // This breaks MINT

// CORRECT:
// This function prints 10
:A 10 . ;
```

2. **Buffer Overflow**: Keep lines under 256 characters
3. **Variable Names**: Only single letters allowed
4. **Function Spacing**: No space between `:` and function letter

### Best Practices
- Strip comments when uploading code
- Test functions individually
- Clear carry/remainder flags when needed
- Use meaningful variable names within single-letter constraint

## Input/Output Ports

### Port Operations
```mint
> #42 #80 /O            // Output #42 to port #80
> #81 /I .              // Input from port #81 and print
>
```

## Control Characters (Terminal Only)
- `^E` - Edit definition
- `^H` - Backspace  
- `^L` - List definitions
- `^R` - Re-edit
- `^S` - Print stack

## Complete Examples

### 1. Fibonacci Sequence (Corrected)
```mint
:F
  n!                    // Get number of iterations
  n 1 < (               // Validate input
    `Error: n must be >= 1` /N
  ) /E (
    0 a! 1 b!           // Initialize first two numbers
    n (                 // Loop n times
      a .               // Print current number
      32 /C             // Print space
      a b + c!          // Calculate next number
      b a!              // Shift numbers
      c b!
    )
    /N                  // Final newline
  )
;

// Usage: 10 F (prints first 10 Fibonacci numbers)
```

### 2. Factorial Function (Corrected)
```mint
:G
  n!                    // Get input number
  n 0 < (               // Check for negative
    `Error: negative input` /N
    -1                  // Return error
  ) /E (
    n 0 = (             // Special case for 0!
      1                 // 0! = 1
    ) /E (
      1 r!              // Initialize result
      n 1 + i!          // Set up loop counter
      /U (              // Loop from 1 to n
        i 1 - i!        // Decrement counter
        i 1 > /W        // Continue while i > 1
        r i * r!        // Multiply result by i
      )
      r                 // Return result
    )
  )
;

// Usage: 5 G . (calculates 5! = 120)
```

### 3. Bubble Sort (Corrected)
```mint
:S
  l!                    // Get array reference
  l /S s!               // Get array size
  s 1 < (               // Check for empty array
    `Error: empty array` /N
  ) /E (
    /U (                // Main sorting loop
      /F c!             // Reset swap flag
      s 1 - (           // One pass through array
        l /i ? x!       // Get current element
        l /i 1 + ? y!   // Get next element
        x y > (         // If out of order
          y l /i ?!     // Swap elements
          x l /i 1 + ?!
          /T c!         // Mark that swap occurred
        )
      )
      c /W              // Continue if swaps made
    )
    // Print sorted array
    `Sorted: `
    s (
      l /i ? .
      32 /C             // Space between numbers
    )
    /N
  )
;

// Usage: [5 3 8 4 2] S
```

### 4. Binary Search (Corrected)
```mint
:B
  target! array! high! low!  // Get parameters
  /U (                       // Search loop
    low high <= (            // While valid range
      low high + 2 / mid!    // Calculate middle
      array mid ? target = ( // If found
        mid .                // Print index
        /F high!             // Exit loop
      ) /E (
        array mid ? target > ( // If middle > target
          mid 1 - high!        // Search left half
        ) /E (                 // Else
          mid 1 + low!         // Search right half
        )
      )
    ) /E (                   // Range invalid
      -1 .                   // Not found
      /F high!               // Exit loop
    )
    low high <= /W           // Continue condition
  )
;

// Usage: [1 3 5 7 9] 5 4 0 B (search for 5 in sorted array)
```

---

