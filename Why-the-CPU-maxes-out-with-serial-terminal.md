<html><head></head><body><p>Yep — that’s a common issue with “lightweight” serial-terminal loops that appear simple but actually peg one CPU core.<br>
Let’s break down <strong>why</strong> and how to fix it.</p>
<hr>
<h3>🧠 Why the CPU maxes out</h3>
<p>Your Python serial-terminal script probably has a loop like this (pseudocode):</p>
<pre><code class="language-python">while True:
    if ser.in_waiting &gt; 0:
        data = ser.read(ser.in_waiting)
        print(data.decode(), end="")
</code></pre>
<p>or sometimes:</p>
<pre><code class="language-python">while True:
    data = ser.read()
    if data:
        print(data)
</code></pre>
<p>The problem:</p>
<ul>
<li>
<p>That <code>while True</code> runs <strong>as fast as Python can spin</strong> when there’s no delay or blocking call.</p>
</li>
<li>
<p>Even if <code>ser.in_waiting == 0</code>, the CPU is constantly checking it — thousands or millions of times per second.</p>
</li>
<li>
<p>Each iteration still calls into PySerial’s C layer → system calls → context switches.</p>
</li>
</ul>
<p>So you’ve created a <strong>busy-polling loop</strong> that eats 100 % of one CPU core.</p>
<hr>
<h3>✅ How to fix it</h3>
<p>You have three main strategies — pick one depending on your needs.</p>
<h4><strong>1. Use blocking read (simplest &amp; lightest)</strong></h4>
<p>Tell PySerial to block until data arrives:</p>
<pre><code class="language-python">import serial

ser = serial.Serial('/dev/ttyUSB0', 9600, timeout=None)  # block forever until data
while True:
    data = ser.readline()  # or ser.read(1)
    print(data.decode(), end="")
</code></pre>
<p>This yields the CPU until data arrives — near-zero CPU when idle.</p>
<p>If you want a timeout to occasionally check for keyboard input or control messages:</p>
<pre><code class="language-python">ser = serial.Serial('/dev/ttyUSB0', 9600, timeout=0.1)
</code></pre>
<p>That loop will only wake up every 0.1 s if no data.</p>
<hr>
<h4><strong>2. Sleep briefly when idle (non-blocking but throttled)</strong></h4>
<p>If you must use non-blocking reads:</p>
<pre><code class="language-python">import time

while True:
    if ser.in_waiting:
        data = ser.read(ser.in_waiting)
        print(data.decode(), end="")
    else:
        time.sleep(0.01)  # 10 ms pause to stop CPU thrash
</code></pre>
<p>That reduces CPU use by orders of magnitude.</p>
<hr>
<h4><strong>3. Use event-driven / async I/O</strong></h4>
<p>For multiple ports or GUI integration, use <code>select</code>, <code>asyncio</code>, or threads:</p>
<pre><code class="language-python">import serial
import selectors

sel = selectors.DefaultSelector()
ser = serial.Serial('/dev/ttyUSB0', 9600, timeout=0)
sel.register(ser, selectors.EVENT_READ)

while True:
    for key, _ in sel.select(timeout=None):
        data = key.fileobj.read(ser.in_waiting or 1)
        print(data.decode(), end="")
</code></pre>
<p>That’s the most efficient pattern for multi-port or scalable setups.</p>
<hr>
<h3>🧩 Quick checklist</h3>

Problem | Symptom | Fix
-- | -- | --
Busy loop | One CPU core 100 % | Add blocking read or sleep()
Timeout = 0 | Polling every microsecond | Use timeout > 0
No delay between reads | “Lightweight” but heavy on CPU | Insert small time.sleep()
GUI freezes | Loop never yields | Use threads or asyncio


<hr>
<p>If you paste your actual script here, I can mark exactly which line causes the CPU spike and show the corrected minimal version that idles properly. Would you like to do that?</p></body></html>


<html><head></head><body><p>Excellent — I can see exactly what’s going on.<br>
Your code is <em>mostly</em> correct, but there’s one part that’s causing the CPU to sit at 100 % load: the <code>serial_reader()</code> thread.</p>
<p>Let’s walk through it, fix it, and give you a properly <strong>efficient 4800 baud</strong> version.</p>
<hr>
<h2>⚙️ Why your code pegs a CPU</h2>
<p>Inside your reader thread:</p>
<pre><code class="language-python">while not STOP_FLAG:
    n = ser.in_waiting
    if n:
        data = ser.read(n)
        ...
</code></pre>
<p>The issue is: when no data is available (<code>n == 0</code>), the loop spins <strong>thousands of times per second</strong>, continuously calling <code>in_waiting</code>.<br>
Even with <code>timeout=0.01</code> on the serial object, you never actually call a <em>blocking read</em>, so that timeout is never used. That’s pure <strong>busy-polling</strong>.</p>
<hr>
<h2>✅ Optimized, low-CPU version</h2>
<p>Here’s the improved code.<br>
It’s functionally identical but uses a <em>blocking read with timeout</em> and a small idle sleep.</p>
<pre><code class="language-python">#!/usr/bin/env python3
import serial
import sys
import threading
import termios
import tty
import time

SERIAL_PORT = "/dev/ttyUSB0"
BAUD_RATE = 4800
STOP_FLAG = False
CHAR_DELAY = 0.07  # delay between transmitted chars

def serial_reader(ser):
    """Read serial data efficiently without maxing CPU."""
    global STOP_FLAG
    while not STOP_FLAG:
        try:
            # blocking read, returns after 0.1 s if no data
            data = ser.read(128)
            if data:
                sys.stdout.write(data.decode(errors="replace"))
                sys.stdout.flush()
            else:
                # light sleep to yield CPU
                time.sleep(0.01)
        except serial.SerialException:
            break

def main():
    global STOP_FLAG
    try:
        ser = serial.Serial(
            SERIAL_PORT,
            BAUD_RATE,
            bytesize=serial.EIGHTBITS,
            parity=serial.PARITY_NONE,
            stopbits=serial.STOPBITS_ONE,
            timeout=0.1,          # &lt;— make read() block for up to 100 ms
        )
    except serial.SerialException as e:
        print(f"Error opening {SERIAL_PORT}: {e}")
        sys.exit(1)

    print(f"Connected to {SERIAL_PORT} at {BAUD_RATE} baud (8N1).")
    print(f"Press Ctrl +C to quit. Sending throttled to {CHAR_DELAY:.2f}s per char.\n")

    reader = threading.Thread(target=serial_reader, args=(ser,), daemon=True)
    reader.start()

    fd = sys.stdin.fileno()
    old_settings = termios.tcgetattr(fd)
    tty.setraw(fd)

    try:
        while True:
            ch = sys.stdin.buffer.read(1)
            if not ch:
                break
            ser.write(ch)
            ser.flush()
            time.sleep(CHAR_DELAY)
    except KeyboardInterrupt:
        print("\nInterrupted. Closing port...")
        STOP_FLAG = True
        reader.join(timeout=1)
        ser.close()
    finally:
        termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)
        print("Serial port closed. Goodbye.")

if __name__ == "__main__":
    main()
</code></pre>
<hr>
<h3>🔋 Improvements explained</h3>

Problem | Fix
-- | --
Busy-polling ser.in_waiting | Use ser.read(128) which blocks up to timeout
Constant loop even when idle | Insert time.sleep(0.01) after empty reads
CPU pegged at 100 % | Drops to ~0 % idle when no serial traffic
Latency fine-tuned for 4800 baud | 100 ms timeout ≈ half a character time per read — efficient and responsive


<hr>
<p>Would you like me to modify it so it also supports <strong>keyboard escape commands</strong> (e.g., <code>Ctrl+X</code> to exit instead of only Ctrl+C)? That’s easy to add.</p></body></html>

