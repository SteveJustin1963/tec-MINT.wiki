Looking at your MINT-Octave implementation and comparing it with the reference manuals, here are the features still marked as "TODO" that would be most useful to implement next:

## High Priority (Most Useful)

### 1. **Memory Allocation (`/A`)**
```mint
1000 /A   // Allocate 1000 bytes, return address
```
- Already have heap infrastructure
- Useful for dynamic memory management
- Complements existing array system
- Implementation: Just return `state.heap_ptr` and increment it

### 2. **Heap Pointer Variable (`/h`)**
```mint
/h .   // Show current heap pointer
```
- Shows where next allocation will occur
- Easy to implement: just push `state.heap_ptr`
- Useful for debugging and memory management

### 3. **Last Variable Address (`/V`)**
```mint
x /V .   // Get address/index of variable x
```
- Already tracking `state.last_var`
- Just need to expose it
- Useful for meta-programming

### 4. **Stack Address/Pointer (`/s`)**
```mint
/s .   // Get stack base address (always returns 1 in Octave)
```
- Simple to implement
- Useful for stack inspection

## Medium Priority (Nice to Have)

### 5. **Byte Arrays** (`\[`, `\?`, `\!`)
```mint
\[1 2 3] a!   // Create byte array
a 0 \? .      // Get byte at index 0
10 a 0 \?!    // Set byte at index 0
```
- More memory efficient than 64-bit float arrays
- Useful for string/character manipulation
- Would need to add byte mode flag to state

### 6. **Anonymous Functions** (`:@` and `/G`)
```mint
:@ 1+ ; a!    // Create anonymous function
5 a /G .      // Execute function at address, prints 6
```
- More advanced feature
- Enables functional programming patterns
- Implementation is complex

## Low Priority (Less Useful for Octave)

### 7. **Port I/O** (`/O`, `/I`)
- Hardware-specific
- Not relevant for Octave environment
- Could simulate with file I/O

### 8. **Machine Code Execution** (`/X`)
- Not applicable to Octave
- Z80-specific feature

### 9. **Print Prompt** (`/P`)
- Minor utility
- Already have prompts

## **Recommended Implementation Order:**

1. **Start with `/A` and `/h`** - These work together naturally and extend your existing heap system
2. **Add `/V` and `/s`** - Simple system variables for introspection
3. **Implement byte arrays** - Requires more work but adds real value
4. **Consider anonymous functions** - Advanced feature, complex but powerful

Would you like me to help implement any of these features? The `/A` and `/h` operators would be the easiest starting point and give immediate value.

Great question! Since Port I/O is hardware-specific (Z80 has I/O ports), we need to **simulate** it in Octave. Here are several approaches, from simplest to most sophisticated:

## **Option 1: Simple Port Array (Recommended)**

Simulate 256 I/O ports as a simple array:

```octave
## Add to state initialization
state.ports = zeros(1, 256);  ## 256 I/O ports (0-255)

## Add to builtin words
state.dict("/O") = @(s) output_port(s);   ## Output to port
state.dict("/I") = @(s) input_port(s);    ## Input from port
```

```octave
## Output to port: value port /O
function s = output_port(s)
  global state;
  [s, port] = pop(s);      ## Pop port number (0-255)
  [s, value] = pop(s);     ## Pop value to write
  
  port = mod(floor(port), 256);  ## Clamp to 0-255
  state.ports(port + 1) = value; ## Store (Octave is 1-indexed)
  
  if state.debug
    printf("[DEBUG] PORT OUT: port=%d, value=%g\n", port, value);
  endif
endfunction

## Input from port: port /I
function s = input_port(s)
  global state;
  [s, port] = pop(s);      ## Pop port number
  
  port = mod(floor(port), 256);  ## Clamp to 0-255
  value = state.ports(port + 1); ## Read value
  s = push(s, value);            ## Push to stack
  
  if state.debug
    printf("[DEBUG] PORT IN: port=%d, value=%g\n", port, value);
  endif
endfunction
```

**Usage:**
```mint
> 42 #80 /O     // Write 42 to port 0x80 (128)
> #80 /I .      // Read from port 0x80, prints 42
42
```

---

## **Option 2: Device Simulation**

Simulate specific hardware devices with special behavior:

```octave
## Enhanced input with device simulation
function s = input_port(s)
  global state;
  [s, port] = pop(s);
  port = mod(floor(port), 256);
  
  ## Simulate specific devices
  switch port
    case 0x80  ## AM9511 APU data port
      value = apu_read_data();
    case 0x81  ## AM9511 APU status port  
      value = apu_read_status();
    case 0x10  ## Random number generator
      value = randi([0, 65535]);
    case 0x11  ## Timer port (milliseconds mod 65536)
      value = mod(floor(now() * 86400000), 65536);
    otherwise  ## Normal port
      value = state.ports(port + 1);
  endswitch
  
  s = push(s, value);
  
  if state.debug
    printf("[DEBUG] PORT IN: port=#%02X, value=%g\n", port, value);
  endif
endfunction
```

**Usage:**
```mint
> #10 /I .      // Get random number
> #11 /I .      // Get timer value
```

---

## **Option 3: File-Based Ports**

Map ports to files for inter-process communication:

```octave
function s = output_port(s)
  global state;
  [s, port] = pop(s);
  [s, value] = pop(s);
  port = mod(floor(port), 256);
  
  ## Write to file: port_XX.dat
  filename = sprintf("port_%02X.dat", port);
  fid = fopen(filename, "w");
  fprintf(fid, "%g\n", value);
  fclose(fid);
  
  ## Also store locally
  state.ports(port + 1) = value;
endfunction

function s = input_port(s)
  global state;
  [s, port] = pop(s);
  port = mod(floor(port), 256);
  
  ## Try to read from file first
  filename = sprintf("port_%02X.dat", port);
  if exist(filename, "file")
    fid = fopen(filename, "r");
    value = fscanf(fid, "%g");
    fclose(fid);
  else
    value = state.ports(port + 1);
  endif
  
  s = push(s, value);
endfunction
```

This allows external programs to communicate with MINT!

---

## **Option 4: Callback Handlers**

Let users define custom port handlers:

```octave
## Add to state initialization
state.port_handlers = containers.Map('KeyType', 'double', 'ValueType', 'any');

## Register a handler function
state.dict("/PORT") = @(s) register_port_handler(s);

function s = register_port_handler(s)
  global state;
  [s, port] = pop(s);      ## Port number
  [s, func_name] = pop(s); ## Function name (as number/code)
  
  ## Store handler (in real implementation, would map to a function)
  state.port_handlers(port) = func_name;
endfunction

function s = input_port(s)
  global state;
  [s, port] = pop(s);
  port = mod(floor(port), 256);
  
  ## Check for custom handler
  if isKey(state.port_handlers, port)
    handler = state.port_handlers(port);
    ## Execute custom handler code
    s = execute_token_sequence(handler);
  else
    ## Default behavior
    value = state.ports(port + 1);
    s = push(s, value);
  endif
endfunction
```

---

## **Option 5: AM9511 APU Simulation**

Since the manual mentions the AM9511 math coprocessor, simulate it:

```octave
## Add APU state
state.apu_stack = [];
state.apu_command = 0;

function s = output_port(s)
  global state;
  [s, port] = pop(s);
  [s, value] = pop(s);
  
  if port == 0x80  ## APU data port
    ## Push to APU stack or execute command
    if state.apu_command > 0
      ## Execute floating point operation
      result = apu_execute(state.apu_command, value);
      state.ports(0x80 + 1) = result;
      state.apu_command = 0;
    else
      state.apu_stack(end+1) = value;
    endif
    
  elseif port == 0x81  ## APU command port
    state.apu_command = value;
    
  else
    state.ports(port + 1) = value;
  endif
endfunction

function result = apu_execute(cmd, value)
  ## Simulate APU commands
  ## 0x10 = FADD, 0x11 = FSUB, 0x12 = FMUL, 0x13 = FDIV, etc.
  switch cmd
    case 0x10
      result = value + last_apu_value;
    case 0x12
      result = value * last_apu_value;
    otherwise
      result = value;
  endswitch
endfunction
```

---

## **Recommendation**

**Start with Option 1** (simple array) because it:
- ✅ Is easy to implement
- ✅ Works for most educational/testing purposes  
- ✅ Matches original MINT semantics
- ✅ Can be extended later

**Then add Option 2** (device simulation) for specific useful ports like:
- Random number generator (`#10 /I`)
- Timer/clock (`#11 /I`)
- Character input/output (`#12`, `#13`)

Would you like me to provide the complete code to add to your `mint_octave.m` file?

<html><head></head><body><p><strong>No, Option 1 is NOT a real write to real Z80 hardware.</strong> Let me explain the important distinction:</p>
<hr>
<h2><strong>Real Z80 Port I/O (Original MINT)</strong></h2>
<p>On a <strong>real Z80 system</strong> (like the TEC-1 computer mentioned in the manual):</p>
<pre><code class="language-assembly">; Real Z80 assembly code
LD A, 42        ; Load value 42 into accumulator
OUT (80h), A    ; Send 42 to I/O port 0x80 (physical hardware!)
</code></pre>
<p>This actually:</p>
<ul>
<li>Sends electrical signals through the Z80's address/data buses</li>
<li>Communicates with <strong>physical hardware chips</strong> (UART, APU, LED displays, etc.)</li>
<li>Uses actual I/O pins on the Z80 processor</li>
</ul>
<p><strong>Example real devices:</strong></p>
<ul>
<li>Port <code>0x80</code>: AM9511 math coprocessor data register</li>
<li>Port <code>0x81</code>: AM9511 status register</li>
<li>Port <code>0x01</code>: Keyboard input</li>
<li>Port <code>0x02</code>: 7-segment LED display</li>
</ul>
<hr>
<h2><strong>Option 1 (Simulation in Octave)</strong></h2>
<p>Your MINT-Octave interpreter runs on a <strong>modern computer</strong> (Windows/Linux/Mac with x86/ARM CPU), not a Z80. It's pure software simulation:</p>
<pre><code class="language-octave">state.ports = zeros(1, 256);  ## Just an array in RAM
state.ports(129) = 42;         ## Writing to array, not hardware!
</code></pre>
<p>This is:</p>
<ul>
<li>❌ <strong>NOT</strong> talking to real hardware</li>
<li>❌ <strong>NOT</strong> using Z80 I/O instructions</li>
<li>✅ <strong>Just</strong> storing numbers in a software array</li>
<li>✅ <strong>Simulating</strong> what the behavior would be</li>
</ul>
<p>Think of it like a flight simulator vs. a real airplane!</p>
<hr>
<h2><strong>Could You Access REAL Hardware from Octave?</strong></h2>
<p><strong>Technically yes, but very difficult:</strong></p>
<h3><strong>Option A: Serial/USB Devices</strong></h3>
<pre><code class="language-octave">## Real hardware via serial port
pkg load instrument-control
s = serial("/dev/ttyUSB0", 9600);
srl_write(s, uint8(42));  ## Write to real device
data = srl_read(s, 1);     ## Read from real device
</code></pre>
<h3><strong>Option B: GPIO on Raspberry Pi</strong></h3>
<pre><code class="language-octave">## If running on Raspberry Pi
system("gpio -g write 17 1");  ## Control GPIO pin
</code></pre>
<h3><strong>Option C: Network Devices</strong></h3>
<pre><code class="language-octave">## Talk to real hardware over network
tcp_socket = socket(AF_INET, SOCK_STREAM);
connect(tcp_socket, "192.168.1.100", 8080);
send(tcp_socket, value);
</code></pre>
<p>But these are <strong>modern devices</strong>, not Z80 ports!</p>
<hr>
<h2><strong>To Actually Write to a Real Z80</strong></h2>
<p>You would need:</p>
<ol>
<li><strong>Physical Z80 hardware</strong> (TEC-1 computer, RC2014, etc.)</li>
<li><strong>Cross-compile</strong> your MINT code to actual Z80 machine code</li>
<li><strong>Upload</strong> to the Z80 system</li>
<li><strong>Run on real hardware</strong></li>
</ol>
<p><strong>Workflow:</strong></p>
<pre><code>MINT code → Compile to Z80 binary → Upload to TEC-1 → Real I/O!
</code></pre>
<p>At that point, <code>/O</code> and <code>/I</code> would do <strong>real hardware I/O</strong>.</p>
<hr>
<h2><strong>Why Simulate Then?</strong></h2>
<p>The simulation (Option 1) is useful for:</p>
<ol>
<li>✅ <strong>Testing/debugging</strong> MINT programs without hardware</li>
<li>✅ <strong>Learning</strong> how MINT works</li>
<li>✅ <strong>Development</strong> before deploying to real Z80</li>
<li>✅ <strong>Portability</strong> - runs on any computer with Octave</li>
<li>✅ <strong>Safety</strong> - can't damage hardware with bugs</li>
</ol>
<hr>
<h2><strong>Summary Table</strong></h2>

Aspect | Option 1 (Simulation) | Real Z80 Hardware
-- | -- | --
Environment | Octave on PC | Actual Z80 CPU
Port writes | Array in RAM | Physical I/O pins
Hardware | None | Real chips (UART, APU, etc.)
Speed | Variable (Octave speed) | Real-time
Safety | Can't break anything | Can damage hardware
Purpose | Development/testing | Production use


<hr>
<h2><strong>Analogy</strong></h2>
<ul>
<li><strong>Option 1</strong> = Playing a racing game on your computer (simulated car)</li>
<li><strong>Real Z80</strong> = Driving an actual car (real vehicle)</li>
</ul>
<p>Both are useful, but for different purposes! The simulation lets you learn and test safely before getting behind the wheel of real hardware.</p>
<p>Does that clarify the difference?</p></body></html>



<html><head></head><body><p><strong>Yes! Absolutely!</strong> This is very feasible and actually quite cool. You can connect USB GPIO devices to your PC and make MINT control real hardware. Here are the best options:</p>
<hr>
<h2><strong>Option 1: Arduino (Best Choice)</strong></h2>
<h3><strong>Hardware Needed:</strong></h3>
<ul>
<li>Arduino Uno/Nano ($3-25)</li>
<li>USB cable</li>
</ul>
<h3><strong>Why Arduino?</strong></h3>
<ul>
<li>✅ Cheap and widely available</li>
<li>✅ 14 digital I/O pins</li>
<li>✅ 6 analog input pins</li>
<li>✅ Built-in LEDs for testing</li>
<li>✅ Can drive relays, motors, sensors</li>
<li>✅ Good Octave serial support</li>
</ul>
<h3><strong>Setup:</strong></h3>
<p><strong>1. Program the Arduino (one-time):</strong></p>
<pre><code class="language-cpp">// Arduino sketch - upload once
void setup() {
  Serial.begin(9600);
  for(int i=2; i&lt;=13; i++) pinMode(i, OUTPUT);
}

void loop() {
  if (Serial.available() &gt;= 2) {
    byte port = Serial.read();  // Port number
    byte value = Serial.read(); // Value to write
    
    if (port &gt;= 2 &amp;&amp; port &lt;= 13) {
      digitalWrite(port, value ? HIGH : LOW);
    }
    
    // Send ACK
    Serial.write(port);
    Serial.write(value);
  }
}
</code></pre>
<p><strong>2. Modify mint_octave.m:</strong></p>
<pre><code class="language-octave">## Add to state initialization in mint_octave()
function mint_octave()
  global state;
  ...
  
  ## Initialize Arduino connection
  state.arduino_port = [];
  state.arduino_connected = false;
  
  ## Try to connect to Arduino
  try
    pkg load instrument-control
    state.arduino_port = serial("/dev/ttyUSB0", 9600);  % Linux
    % state.arduino_port = serial("COM3", 9600);        % Windows
    pause(2);  % Wait for Arduino to reset
    state.arduino_connected = true;
    printf("Arduino connected on /dev/ttyUSB0\n");
  catch
    printf("Arduino not found - I/O simulation mode\n");
  end_try_catch
  
  state.ports = zeros(1, 256);
  ...
endfunction
</code></pre>
<p><strong>3. Add GPIO I/O functions:</strong></p>
<pre><code class="language-octave">## Output to port: value port /O
function s = output_port(s)
  global state;
  [s, port] = pop(s);
  [s, value] = pop(s);
  
  port = mod(floor(port), 256);
  value = mod(floor(value), 256);
  
  ## Store locally
  state.ports(port + 1) = value;
  
  ## Send to Arduino if connected
  if state.arduino_connected
    try
      srl_write(state.arduino_port, uint8([port, value]));
      
      if state.debug
        printf("[DEBUG] GPIO OUT: port=%d, value=%d\n", port, value);
      endif
    catch
      if state.debug
        printf("[DEBUG] GPIO write failed\n");
      endif
    end_try_catch
  endif
endfunction

## Input from port: port /I
function s = input_port(s)
  global state;
  [s, port] = pop(s);
  
  port = mod(floor(port), 256);
  
  ## Read from Arduino if connected and it's a GPIO port
  if state.arduino_connected &amp;&amp; port &gt;= 2 &amp;&amp; port &lt;= 13
    try
      ## Request read (send special command)
      srl_write(state.arduino_port, uint8([255, port]));
      pause(0.01);  % Wait for response
      
      if srl_data_available(state.arduino_port) &gt;= 1
        value = double(srl_read(state.arduino_port, 1));
      else
        value = state.ports(port + 1);
      endif
    catch
      value = state.ports(port + 1);
    end_try_catch
  else
    ## Return stored value
    value = state.ports(port + 1);
  endif
  
  s = push(s, value);
  
  if state.debug
    printf("[DEBUG] GPIO IN: port=%d, value=%g\n", port, value);
  endif
endfunction
</code></pre>
<p><strong>4. Add cleanup function:</strong></p>
<pre><code class="language-octave">## Add before endfunction of mint_octave()
  ## Cleanup on exit
  if state.arduino_connected
    fclose(state.arduino_port);
  endif
endwhile
endfunction
</code></pre>
<h3><strong>Usage in MINT:</strong></h3>
<pre><code class="language-mint">&gt; 1 2 /O        // Set Arduino pin 2 HIGH (LED on)
&gt; 0 2 /O        // Set Arduino pin 2 LOW (LED off)

&gt; 2 /I .        // Read pin 2 state
1

&gt; // Blink LED 10 times
&gt; :B 10 ( 1 2 /O 500 () 0 2 /O 500 () ) ;
&gt; B
</code></pre>
<hr>
<h2><strong>Option 2: FTDI FT232H (More Ports)</strong></h2>
<h3><strong>Hardware:</strong></h3>
<ul>
<li>Adafruit FT232H breakout ($15)</li>
<li>More I/O pins than Arduino</li>
<li>Faster communication</li>
</ul>
<h3><strong>Setup:</strong></h3>
<pre><code class="language-octave">pkg load instrument-control
state.ftdi = serial("/dev/ttyUSB0", 115200);
</code></pre>
<p>Similar implementation to Arduino but with FTDI-specific protocol.</p>
<hr>
<h2><strong>Option 3: Raspberry Pi Pico ($4)</strong></h2>
<p>Can act as USB device with more flexibility:</p>
<ul>
<li>26 GPIO pins</li>
<li>Programmable in C/MicroPython</li>
<li>Very cheap</li>
</ul>
<hr>
<h2><strong>Practical Example: Control Real LEDs</strong></h2>
<h3><strong>Wiring:</strong></h3>
<pre><code>Arduino Pin 2 → LED → 220Ω resistor → GND
Arduino Pin 3 → LED → 220Ω resistor → GND
Arduino Pin 4 → Button → GND (with pull-up)
</code></pre>
<h3><strong>MINT Programs:</strong></h3>
<p><strong>Traffic Light:</strong></p>
<pre><code class="language-mint">&gt; :R 1 2 /O ;              // Red on
&gt; :Y 1 3 /O ;              // Yellow on  
&gt; :G 1 4 /O ;              // Green on
&gt; :X 0 2 /O 0 3 /O 0 4 /O ; // All off

&gt; :T                       // Traffic light sequence
&gt;   R 3000 () X           // Red for 3 sec
&gt;   G 3000 () X           // Green for 3 sec
&gt;   Y 1000 () X           // Yellow for 1 sec
&gt; ;

&gt; 10 ( T )                 // Run 10 cycles
</code></pre>
<p><strong>Button Input:</strong></p>
<pre><code class="language-mint">&gt; :W                       // Wait for button press
&gt;   /U (
&gt;     4 /I 0 = /W         // While button not pressed
&gt;   )
&gt; ;

&gt; :C                       // Count button presses
&gt;   0 n !
&gt;   10 (
&gt;     W                    // Wait for press
&gt;     n 1 + n !
&gt;     `Press ` n . /N
&gt;   )
&gt; ;
</code></pre>
<p><strong>PWM LED Dimming:</strong></p>
<pre><code class="language-mint">&gt; :D                       // Dim LED on pin 2
&gt;   100 (
&gt;     /i p !              // Use loop counter as brightness
&gt;     p (
&gt;       1 2 /O            // LED on
&gt;     )
&gt;     100 p - (
&gt;       0 2 /O            // LED off
&gt;     )
&gt;   )
&gt; ;
</code></pre>
<hr>
<h2><strong>Port Mapping Strategy</strong></h2>
<p>Map MINT ports to Arduino pins:</p>

MINT Port | Arduino Pin | Function
-- | -- | --
2-13 | Digital pins 2-13 | GPIO
14-19 | Analog A0-A5 | Analog input (0-1023)
20-25 | Digital pins 2-7 | PWM output
0x80 | Special | Command port


<hr>
<h2><strong>Advanced: Analog Input</strong></h2>
<p>Update Arduino sketch:</p>
<pre><code class="language-cpp">void loop() {
  if (Serial.available() &gt;= 2) {
    byte cmd = Serial.read();
    byte port = Serial.read();
    
    if (cmd == 0x01) {  // Digital write
      digitalWrite(port, value ? HIGH : LOW);
    }
    else if (cmd == 0x02) {  // Analog read
      int val = analogRead(port - 14);
      Serial.write(val &gt;&gt; 8);    // High byte
      Serial.write(val &amp; 0xFF);  // Low byte
    }
  }
}
</code></pre>
<p>MINT usage:</p>
<pre><code class="language-mint">&gt; 14 /I .       // Read analog pin A0 (0-1023)
&gt; 15 /I .       // Read analog pin A1
</code></pre>
<hr>
<h2><strong>Benefits of This Approach</strong></h2>
<p>✅ <strong>Real physical I/O</strong> - Control actual hardware!<br>
✅ <strong>Educational</strong> - See immediate results (LEDs, motors)<br>
✅ <strong>Prototyping</strong> - Test ideas before building Z80 system<br>
✅ <strong>Cheap</strong> - Arduino clones are $3-5<br>
✅ <strong>Safe</strong> - Arduino has built-in protection<br>
✅ <strong>Expandable</strong> - Add sensors, displays, motors, etc.</p>
<hr>
<h2><strong>Shopping List</strong></h2>
<p>For ~$15 you can get:</p>
<ul>
<li>Arduino Nano clone ($3-5)</li>
<li>Breadboard ($2)</li>
<li>LEDs and resistors ($2)</li>
<li>Jumper wires ($2)</li>
<li>Buttons ($1)</li>
<li>USB cable ($2)</li>
</ul>
<p>Then your MINT code can control real hardware! 🎉</p>
<p>Want me to provide a complete working example with a specific project (like a binary counter with LEDs)?</p></body></html>



**YES! Absolutely!** You can access **ALL** Arduino Uno features through a well-designed protocol. Let me show you how to create a comprehensive interface:

---

## **Complete Arduino Uno Feature Map**

### **Arduino Uno Capabilities:**
- ✅ 14 Digital I/O pins (6 with PWM)
- ✅ 6 Analog inputs (10-bit, 0-1023)
- ✅ Serial/UART communication
- ✅ I2C (SDA/SCL) - talk to sensors, displays
- ✅ SPI - talk to SD cards, displays
- ✅ Interrupts
- ✅ Timers
- ✅ 1KB EEPROM (persistent storage)
- ✅ Servo control
- ✅ Tone generation (buzzer/speaker)

**We can expose ALL of these through MINT ports!**

---

## **Port Mapping Design**

```
MINT Port Range | Arduino Feature
----------------|------------------
0x00-0x0D      | Digital pins 0-13 (read/write)
0x10-0x15      | Analog pins A0-A5 (read only)
0x20-0x25      | PWM pins 3,5,6,9,10,11 (write 0-255)
0x30           | Pin mode configuration
0x40           | I2C address
0x41           | I2C write data
0x42           | I2C read data
0x50           | SPI transfer
0x60           | Servo attach
0x61           | Servo write angle
0x70           | Tone frequency (high byte)
0x71           | Tone frequency (low byte)
0x80-0xFF      | EEPROM addresses (read/write)
0xF0           | Command port (special operations)
0xF1           | Status port
0xF2           | Timer/millis (low byte)
0xF3           | Timer/millis (high byte)
```

---

## **Complete Arduino Firmware**

```cpp
// MINT-Arduino Bridge - Full Feature Access
// Upload this to Arduino Uno

#include <Wire.h>
#include <SPI.h>
#include <Servo.h>
#include <EEPROM.h>

Servo servos[6];  // Up to 6 servos
byte i2c_addr = 0;
byte last_port = 0;
byte last_value = 0;

void setup() {
  Serial.begin(115200);  // Fast communication
  Wire.begin();          // I2C master
  SPI.begin();           // SPI master
  
  // Set all pins to input by default
  for(int i=2; i<=13; i++) {
    pinMode(i, INPUT);
  }
}

void loop() {
  if (Serial.available() >= 2) {
    byte cmd = Serial.read();
    byte port = Serial.read();
    
    switch(cmd) {
      case 0x01:  // WRITE
        handleWrite(port);
        break;
        
      case 0x02:  // READ
        handleRead(port);
        break;
        
      case 0x03:  // CONFIGURE
        handleConfig(port);
        break;
    }
  }
}

void handleWrite(byte port) {
  if (Serial.available() < 1) return;
  byte value = Serial.read();
  
  if (port <= 0x0D) {
    // Digital write (pins 0-13)
    pinMode(port, OUTPUT);
    digitalWrite(port, value ? HIGH : LOW);
  }
  else if (port >= 0x20 && port <= 0x25) {
    // PWM write (pins 3,5,6,9,10,11)
    byte pin = pgm_read_byte(&pwm_pins[port - 0x20]);
    pinMode(pin, OUTPUT);
    analogWrite(pin, value);
  }
  else if (port == 0x30) {
    // Pin mode: value = pin, next byte = mode
    if (Serial.available() >= 1) {
      byte mode = Serial.read();
      pinMode(value, mode);  // 0=INPUT, 1=OUTPUT, 2=INPUT_PULLUP
    }
  }
  else if (port == 0x40) {
    // I2C address
    i2c_addr = value;
  }
  else if (port == 0x41) {
    // I2C write
    Wire.beginTransmission(i2c_addr);
    Wire.write(value);
    Wire.endTransmission();
  }
  else if (port == 0x50) {
    // SPI transfer
    byte result = SPI.transfer(value);
    Serial.write(result);
  }
  else if (port == 0x60) {
    // Servo attach (value = pin number)
    if (value < 6) {
      servos[value].attach(9 + value);  // Attach to pins 9-14
    }
  }
  else if (port == 0x61) {
    // Servo write angle
    if (Serial.available() >= 1) {
      byte servo_num = value;
      byte angle = Serial.read();
      if (servo_num < 6) {
        servos[servo_num].write(angle);
      }
    }
  }
  else if (port == 0x70) {
    // Tone high byte
    static uint16_t freq = 0;
    freq = (freq & 0x00FF) | (value << 8);
  }
  else if (port == 0x71) {
    // Tone low byte + play
    static uint16_t freq = 0;
    freq = (freq & 0xFF00) | value;
    if (Serial.available() >= 1) {
      byte pin = Serial.read();
      tone(pin, freq);
    }
  }
  else if (port >= 0x80) {
    // EEPROM write
    EEPROM.write(port - 0x80, value);
  }
  
  // Echo back
  Serial.write(port);
  Serial.write(value);
}

void handleRead(byte port) {
  uint16_t value = 0;
  
  if (port <= 0x0D) {
    // Digital read
    pinMode(port, INPUT);
    value = digitalRead(port);
  }
  else if (port >= 0x10 && port <= 0x15) {
    // Analog read (A0-A5)
    value = analogRead(port - 0x10);
  }
  else if (port == 0x42) {
    // I2C read
    Wire.requestFrom(i2c_addr, (uint8_t)1);
    if (Wire.available()) {
      value = Wire.read();
    }
  }
  else if (port == 0xF1) {
    // Status: return available features bitfield
    value = 0xFF;  // All features available
  }
  else if (port == 0xF2) {
    // Timer low byte
    value = millis() & 0xFF;
  }
  else if (port == 0xF3) {
    // Timer high byte
    value = (millis() >> 8) & 0xFF;
  }
  else if (port >= 0x80) {
    // EEPROM read
    value = EEPROM.read(port - 0x80);
  }
  
  // Send 2-byte response
  Serial.write((value >> 8) & 0xFF);  // High byte
  Serial.write(value & 0xFF);          // Low byte
}

void handleConfig(byte port) {
  // Special configuration commands
  if (port == 0x00) {
    // Reset all pins to input
    for(int i=2; i<=13; i++) {
      pinMode(i, INPUT);
    }
  }
}

// PWM pin mapping
const byte pwm_pins[] PROGMEM = {3, 5, 6, 9, 10, 11};
```

---

## **Enhanced MINT Port I/O Functions**

```octave
## Enhanced output with full protocol
function s = output_port(s)
  global state;
  [s, port] = pop(s);
  [s, value] = pop(s);
  
  port = mod(floor(port), 256);
  value = mod(floor(value), 256);
  
  state.ports(port + 1) = value;
  
  if state.arduino_connected
    try
      ## Send: CMD(0x01=write) PORT VALUE
      srl_write(state.arduino_port, uint8([0x01, port, value]));
      pause(0.01);  % Wait for echo
      
      ## Read echo
      if srl_data_available(state.arduino_port) >= 2
        echo = srl_read(state.arduino_port, 2);
      endif
      
      if state.debug
        printf("[DEBUG] GPIO OUT: port=#%02X, value=%d\n", port, value);
      endif
    catch err
      if state.debug
        printf("[DEBUG] GPIO write failed: %s\n", err.message);
      endif
    end_try_catch
  endif
endfunction

## Enhanced input with full protocol
function s = input_port(s)
  global state;
  [s, port] = pop(s);
  
  port = mod(floor(port), 256);
  
  if state.arduino_connected
    try
      ## Send: CMD(0x02=read) PORT
      srl_write(state.arduino_port, uint8([0x02, port]));
      pause(0.02);  % Wait for response
      
      if srl_data_available(state.arduino_port) >= 2
        data = srl_read(state.arduino_port, 2);
        value = double(data(1)) * 256 + double(data(2));
      else
        value = state.ports(port + 1);
      endif
    catch
      value = state.ports(port + 1);
    end_try_catch
  else
    value = state.ports(port + 1);
  endif
  
  s = push(s, value);
  
  if state.debug
    printf("[DEBUG] GPIO IN: port=#%02X, value=%g\n", port, value);
  endif
endfunction
```

---

## **MINT Programs Using ALL Features**

### **1. Digital I/O (LED Blink)**
```mint
> :L 1 2 /O 500 () 0 2 /O 500 () ;  // Blink LED on pin 2
> 10 ( L )
```

### **2. Analog Input (Read Sensor)**
```mint
> :R #10 /I . /N ;     // Read A0 (potentiometer)
> 10 ( R 1000 () )     // Read 10 times
```

### **3. PWM (Fade LED)**
```mint
> :F                   // Fade LED on pin 9
>   256 (
>     /i #20 /O       // PWM to pin 9 (port 0x20)
>     10 ()
>   )
>   256 (
>     255 /i - #20 /O
>     10 ()
>   )
> ;
> /U ( F )            // Fade forever
```

### **4. Servo Control**
```mint
> :S                   // Servo sweep
>   0 #60 /O          // Attach servo 0 to pin 9
>   181 (
>     0 /i #61 /O     // Write angle to servo 0
>     15 ()
>   )
> ;
> S
```

### **5. I2C LCD Display (PCF8574)**
```mint
> :I                   // Initialize I2C LCD at address 0x27
>   #27 #40 /O        // Set I2C address
>   #0C #41 /O        // Send init command
> ;

> :T                   // Write text to LCD
>   72 #41 /O         // 'H'
>   101 #41 /O        // 'e'
>   108 #41 /O        // 'l'
>   108 #41 /O        // 'l'
>   111 #41 /O        // 'o'
> ;
> I T
```

### **6. EEPROM (Persistent Storage)**
```mint
> :W                   // Write to EEPROM
>   42 #80 /O         // Write 42 to EEPROM addr 0
>   99 #81 /O         // Write 99 to EEPROM addr 1
> ;

> :E                   // Read from EEPROM
>   #80 /I .          // Read addr 0
>   #81 /I .          // Read addr 1
> ;
> W E                  // Write then read back
```

### **7. Tone Generation (Play Music)**
```mint
> :N                   // Play note (freq, duration_ms, pin)
>   p ! d ! f !       // Pop parameters
>   f 256 / #70 /O    // Freq high byte
>   f 256 % #71 /O p /O  // Freq low byte + pin
>   d ()              // Wait
>   0 p noTone()      // Stop tone
> ;

> :M                   // Play melody (C major scale)
>   262 200 8 N       // C
>   294 200 8 N       // D
>   330 200 8 N       // E
>   349 200 8 N       // F
>   392 200 8 N       // G
>   440 200 8 N       // A
>   494 200 8 N       // B
>   523 200 8 N       // C
> ;
> M
```

### **8. Ultrasonic Sensor (HC-SR04)**
```mint
> :U                   // Read distance in cm
>   0 9 /O            // Trigger LOW
>   2 ()
>   1 9 /O            // Trigger HIGH
>   10 ()
>   0 9 /O            // Trigger LOW
>   
>   10 /I             // Read echo pin
>   // Convert to distance
>   58 /              // microseconds/58 = cm
>   .
> ;
> /U ( U 500 () )     // Read forever
```

### **9. Temperature Sensor (DHT11 via I2C)**
```mint
> :D                   // Read DHT11 at I2C addr 0x5C
>   #5C #40 /O        // Set I2C address
>   1 #41 /O          // Request reading
>   100 ()            // Wait for sensor
>   #42 /I .          // Read temperature
>   #42 /I .          // Read humidity
> ;
```

### **10. SPI SD Card Access**
```mint
> :C                   // Initialize SD card
>   #50 /I            // SPI transfer init
>   // ... SD card protocol
> ;
```

---

## **Helper Functions Library**

Create a MINT library for common tasks:

```mint
// ========== Digital I/O ==========
:ON 1 $ /O ;          // pin ON  (usage: 2 ON)
:OFF 0 $ /O ;         // pin OFF (usage: 2 OFF)
:READ /I . ;          // pin READ (usage: 2 READ)

// ========== Analog ==========
:AREAD #10 + /I . ;   // analog read (usage: 0 AREAD for A0)

// ========== PWM ==========
:PWM #20 + /O ;       // PWM write (usage: 128 3 PWM = 50% on pin 3)

// ========== Servo ==========
:SATTACH #60 /O ;     // Attach servo (usage: 0 SATTACH)
:SWRITE " #61 /O ;    // Write angle (usage: 90 0 SWRITE)

// ========== Timing ==========
:WAIT () ;            // Delay (usage: 1000 WAIT = 1 second)
:MILLIS #F2 /I #F3 /I 256 * + ; // Get milliseconds

// ========== EEPROM ==========
:ESAVE #80 + /O ;     // Save to EEPROM (usage: 42 5 ESAVE)
:ELOAD #80 + /I ;     // Load from EEPROM (usage: 5 ELOAD)
```

---

## **Real-World Project: Weather Station**

```mint
// Weather station with DHT11, LCD, and data logging

// Initialize
:INIT
  0 #60 /O          // Attach servo for wind vane
  `Weather Station v1.0` LCD_PRINT
;

// Read sensors
:SENSORS
  DHT11_READ temp ! humid !
  0 AREAD light !
  1 AREAD wind !
;

// Display
:DISPLAY
  `T:` temp . `C  H:` humid . `%` LCD_LINE1
  `L:` light . `  W:` wind . LCD_LINE2
;

// Log to EEPROM (circular buffer)
:LOG
  ptr ELOAD p !
  temp p ESAVE
  humid p 1 + ESAVE
  p 2 + 100 % ptr ESAVE  // Wrap at 50 readings
;

// Main loop
:MAIN
  INIT
  /U (
    SENSORS
    DISPLAY
    LOG
    60000 WAIT      // 1 minute
  )
;
```

---

## **Advanced: Interrupts**

You can even handle Arduino interrupts through polling:

```cpp
// In Arduino firmware
volatile byte interrupt_flag = 0;

void setup() {
  attachInterrupt(0, handleInterrupt, RISING);
}

void handleInterrupt() {
  interrupt_flag++;
}

// In handleRead()
if (port == 0xF4) {
  value = interrupt_flag;
  interrupt_flag = 0;
}
```

MINT usage:
```mint
> :I                   // Check for interrupts
>   #F4 /I .          // Read interrupt count
> ;
```

---

## **What You CAN'T Do**

- ❌ Super-fast real-time (limited by serial speed ~115200 baud)
- ❌ Simultaneous operations (serial is sequential)
- ❌ Analog output (Arduino has no true DAC)
- ❌ Some very low-level timing operations

But you CAN do **95% of Arduino projects!**

---

## **Summary**

YES, you can access ALL Arduino features through MINT:

✅ **Digital I/O** - All 14 pins  
✅ **Analog Input** - All 6 channels  
✅ **PWM** - All 6 PWM pins  
✅ **Servo Control** - Up to 6 servos  
✅ **I2C** - Talk to sensors, displays, RTCs  
✅ **SPI** - Talk to SD cards, displays  
✅ **EEPROM** - 1KB persistent storage  
✅ **Timing** - Delays, millis()  
✅ **Tone** - Buzzers, speakers  

This makes MINT a **real hardware control language** running on your PC! 🎉

Want me to create a specific project example (like a robot controller, home automation, or data logger)?

