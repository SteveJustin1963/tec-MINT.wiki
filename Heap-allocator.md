<html><head></head><body><p>Perfect — and this makes total sense given how MINT’s heap model and array syntax work.<br>
Let’s unpack exactly what <code>/A</code> is, what it’s <em>for</em>, and how to implement it correctly in your current MINT-Octave interpreter.</p>
<hr>
<h2>🧠 1️⃣ Concept: What <code>/A</code> Does</h2>
<p><code>/A</code> is a <strong>raw heap allocator</strong> — like <code>malloc()</code> in C or <code>new uint8_t[n]</code> in C++.</p>
<p>It:</p>
<ul>
<li>
<p>Takes one argument → the number of <strong>bytes</strong> (or words) to allocate.</p>
</li>
<li>
<p>Returns one result → a <strong>pointer (address)</strong> into the interpreter’s heap.</p>
</li>
<li>
<p>Does <em>not</em> initialise memory, unlike <code>\[ ... ]</code>.</p>
</li>
<li>
<p>Has no header for size (so <code>/S</code> doesn’t work on it).</p>
</li>
</ul>
<p>Essentially, <code>/A</code> reserves a <strong>contiguous region</strong> of the global heap array and returns the index of the first cell.</p>
<hr>
<h2>🧩 2️⃣ What You Already Have</h2>
<p>Right now, you have:</p>
<ul>
<li>
<p>A heap (<code>state.heap</code>).</p>
</li>
<li>
<p>Bracket array constructors (<code>[ ... ]</code>) that push <em>typed arrays</em> into that heap.</p>
</li>
<li>
<p>A <code>/S</code> operator that reads their size (because those arrays store a header or known count).</p>
</li>
</ul>
<p><code>/A</code> will skip all that header bookkeeping — it just moves the heap pointer forward by <em>N</em> bytes (or cells) and returns the base address.</p>
<hr>
<h2>⚙️ 3️⃣ How It Should Behave in Practice</h2>

Code | Effect | Notes
-- | -- | --
1000 /A | allocate 1000 bytes → returns base address (say 12000) | memory not initialised
3 /A a ! | allocate 3 bytes, store address in a | like a tiny uninitialised byte array
a 0 /? | read first byte | returns undefined until you write something
10 a 1 /? /! | write 10 into offset 1 | works just like normal arrays


<hr>
<p>Would you like me to show the <strong>complete patch lines</strong> you can insert into your current MINT-Octave source (in the right places, near <code>[ ]</code> and <code>/S</code>), so you can test <code>/A</code> immediately?</p></body></html>


///////////


<html><head></head><body><p>✅ Yes — <code>/A</code> <strong>is implemented</strong> in the Z80 MINT listing you provided.</p>
<p>You can see it here:</p>
<pre><code>0600                PAGE6:
0600                             ; allocates raw heap memory in bytes (ignores byte mode)
0600                             ; n -- a
0600                ALLOC_:
0600   D1                     POP   de
0601   2A 76 0C               LD   hl,(vHeapPtr)
0604   E5                     PUSH   hl
0605   19                     ADD   hl,de
0606   22 76 0C               LD   (vHeapPtr),hl
0609                ANOP_:
0609   FD E9                  JP   (iy)
</code></pre>
<h3>✅ What this means</h3>
<ul>
<li>
<p>The label <code>ALLOC_</code> is the actual machine implementation of the <code>/A</code> operator.</p>
</li>
<li>
<p>It pops a size (<code>n</code>) from the stack and returns a pointer (<code>a</code>) to the newly allocated block in <code>HL</code>.</p>
</li>
<li>
<p>It updates the heap pointer stored at <code>vHeapPtr</code> (<code>0C76h</code>).</p>
</li>
</ul>
<h3>🔍 Summary of its behavior</h3>

Step | Instruction | Effect
-- | -- | --
POP DE | Get the requested allocation size (bytes) |  
LD HL,(vHeapPtr) | Load the current heap pointer |  
PUSH HL | Push the base address of the new block (to return) |  
ADD HL,DE | Advance the heap pointer by N bytes |  
LD (vHeapPtr),HL | Save the new heap pointer |  
JP (IY) | Return to interpreter loop |  


<h3>📦 MINT meaning</h3>
<p>Thus, <code>/A</code> on Z80 MINT works exactly as described in the original manual you quoted — it:</p>
<ul>
<li>
<p>Allocates <code>N</code> bytes from the heap.</p>
</li>
<li>
<p>Returns the base address (pointer).</p>
</li>
<li>
<p>Does <strong>not</strong> initialize memory.</p>
</li>
<li>
<p>Does <strong>not</strong> store size info (so <code>/S</code> doesn’t apply).</p>
</li>
</ul>
<p>✅ <strong>Conclusion:</strong><br>
<code>/A</code> <strong>is implemented in the Z80 build</strong> (at <code>ALLOC_</code>, address <code>$0600</code>), fully functional and mapped to <strong>Alt-code A</strong> (<code>IALTCODES</code> entry at <code>01EFh → lsb(alloc_)</code>).</p></body></html>


