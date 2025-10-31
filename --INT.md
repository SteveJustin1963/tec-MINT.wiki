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