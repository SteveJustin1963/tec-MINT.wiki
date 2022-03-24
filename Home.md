# chat log

JH and SJ
Jan 2, 2021, 
 
jh
- Hey Stephen, I've been talking a bit with Sandor, 
- the one who wrote C code that code you were trying to understand a few months ago. 
- I agree we need to bring it to the z80. It's much simpler than forth to implement
sj
- Thanks for agreeing, 
- I went for it like a candy eyed child, compact, fast, sweet and most of all esoteric. 
- For its code size, an experienced programmer could z80 it, in short time. 
- Sandor is also Hungarian like me, though he is from the old world and I from born in Sydney, 
- none the less we connected as friends. 
- I found it hard to keep up with his knowledge in chats, 
- but his humour and skill is up there.
jh
- Yes Sandor is good value. 
- He kept sending me cryptic bits of code until I decided to start paying attention. 
- It's a nice little language it's just interpreted not compiled 
- so it's not really a forth but it shares a lot in common with it. 
- Our actually works be hard to compile it so it could be made as fast as forth or faster with a bit of work. 
- I think it might be a good candidate for programming the TEC-1 (although the serial io problem remains to be solved). 
- That sample C code he sent is ridiculously compressed and stripped of any helpful variable names 
- but the execution model it uses is incredibly simple because it only works with characters (with a few exceptions), 
- this means that everything, commands, variables, user defined functions are just one character 
- so they can be looked up in a table with 127 slots. 
- This makes the reading from the input and the looking up of the routine to execute very simple. 
- You device your own function with {X .... } 
- And all that does is put the address of the body into the table 
- so that when it sees X, its just looks up that address. 
- Because it's interpreted, it executes the source code, not any compiled code. 
- Anyway I wouldn't bother trying to understand the code he gave you, you need an expanded and commented version. 
- Brian linked to a stable sure with by someone else, 
- he refactored the code so you might want to look at that. 
- Meanwhile I have written a version of it in JavaScript called ts-stable which is on my GitHub. 
- https://github.com/jhlagado/ts-stable
- You can see a working version of it running here 
- https://jhlagado.github.io/ts-stable/

- I'll be working on some things related to this. 
- I think a Z80 version once I've finished playing with JavaScript and C versions.
- jhlagado/ts-stable in github.com

sj
- Hi John, i want to run your forth only in ram from 800-3000, 6 stacked 2k ram chips. 
- what is the correct config for constants.z80 file ? so it all fits in there? thanks

jh
- I have a series of constants declared in a file. 
- I guess it could be moved up into ram but there's still the serial communicated. 
- Right now that's expecting a routine at 38h because of interrupt mode 1. 
- Forth is written to start at 0 because that's where reset puts the PC 
- but if you can jump to 800 then the code could be moved there. 
- I can test all this but what about the interrupt vector problem? 
- There are ways around this, then but interrupt mode 2 is fairly complicated

sj
- thanks  , Ill have to study up on int modes. 
- btw whats the way to find each code block for each forth word? 
- was hoping to use them as subs in asm code am writing.

jh
- Each forth word has a label with its name on it. 
- So the name usually follows the ascii chars in the word. 
- For example; add word is called PLUS, the multiply is STAR etc.
- it's easier to call machine code from Forth than the other way round. 
- I can explain the way the forth engine works but that would probably be easier over a Zoom chat sometime. 
- Basically you have two pointers HL and DE which point at the current and next instruction. 
- You need to set it up right before you call a Forth word and getting back again. 
- Also Forth has special uses for the BC and the IX registers. 
- So my advice is for you to write your to level routines in Forth and only call into machine code routines when needed to speed them up.

jh
- Let me know if you need more help on Forth. 
- When I implemented Firth I was still pretty much a beginner in the language. 
- I'm currently working on an updated and I think better version of Forth to run on the Z80. 
- The goal with a little help on the hardware side from Craig Jones is a practical Forth development system.

sj
- i looked at ur zedforth, compiles to 4.5k, wow almost fits.
jh
- it's coming along. I'm not sure what the size is, 
- I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. 
- this will be a more complete Forth than Firth.
- although I may mix more of the code between the two projects to get the right mix.
- you should be able to read the zedforth more easily, 
- this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. 
- you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor, 
- it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them 😡)
- I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. 
- I have a few ideas, not as small as STABLE or SIMPL but more capable.
- my plan is for a series of posts on how zedforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 
- but not until I've got it running on real hardware. Nothing abstract or simulated.

sj
- yes forth chat is needed in the tec1 group. when combined with a little hardware were off.  
- maybe if we also had a 4-command forth. ie (read, write, run, asm) that concatenates between :....; i can throw projects into the group.

jh
- yeah a Forth style assembler is really needed. they exist, 
- normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. 
- I need to think about that a bit more.

sj
- awesome. Im all for this creative retro. analysis, splitting the z80 atom. 
- all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. 
- but ur right. its amazing how fancy the assembler syntax gets and its parallel forth universe buddy.
- the 3 dimensional asm universe plus the firth macro dimension and worm hole concatenation.
- the four-command forth would be stripped firth and add asm inline? its like subtractive programming?
- also, i found out the other day the out() can output three bytes simultaneously on data and addresses lines

jh
- yes that's one of those z80 instructions. 
- we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). 
- there are a lot of things like that. 
- One of the tedious things about assembly for the z80 is that it has over 700 instruction that really dont all that much. 
- you could imagine a series of Forth compile time words that worked more like this
- ( add two numbers n n -- n )
```
: + C! add ;
```
- or something. I need to think about this a bit more.

Jul 29

sj
- HI. I appreciate your devotion and quality of all your public communication. I struggle with that. 
- Btw i saw your zedforth, wow its tiny. is it finished? 
- ur reddit post was interesting with balancing out register use statistically. 
- Sydney lock down keeps me in front of the pc too much. 
- Found a wiki on dynamic programming; seems so much like forth again. Efficient use of small powerful algorithm with efficient register use seem key to all this fun.

jh
- Hi Stephen, ZedForth is tiny because it's mostly empty! 
- It's under active development at the moment but it's really unfinished so don't infer too much from it just yet. 
- I am writing this the "right way" this time but using Test Driven Development (TDD) strategies as much as possible. 
- It would be worth checking in every few days to see the progress if you're interested. 
- Start by looking at TEST.Z80 and I'll be adding to our piece by piece.
- For a more complete Forth take a look at stc-forth 
- which I think you will find more understandable than Firth. 
- It doesn't use weird macros and stc stands for subroutine threaded code which is a little less mystical than direct threaded Forths like camel forth. 
- It's really just a bunch of subroutine calls.
- After getting a fair way down the track I started thinking that these Forths I was building were not performant enough 
- so I started to look closer at my design decisions and started comparing and measuring different execution strategies. 
- I have now decided that trying to design the fastest Forth available for the z80 is a worthy goal. 
- Forth is basically a compiler so I'm wanting it to generate a better quality of machine code that runs fast. 
- I really hadn't been concentrating enough on this performance aspect until now. 
- I'll be presenting something at this month's Forth 2020 meeting. 
- I'll send you the video of its any good.
- This is all part of a project that I'm doing with Craig Jones 
- although he is probably running out of patience with me. 
- ZedForth is my third attempt. I hope to get out of this cycle of writing and rewriting Forth! 
- Eventually we will have a decent Forth so that people can stop running BASIC 🤮

August 9

sj
- hi. is it time to test drive Zed yet?

jh
- Good question! 🙂 Still a week or two away. 
- I've got most of the parts in place but right now it can only run tests, not the command line.
- But it will be faster. You can see I've started a series of posts on the assembly language that is backing it.
- I'm preparing a talk for this week's forth 2020 zoom. I would have liked to have finished it of course. It just takes a while in assembler

sj
- cool. good things take time. i goofed up my 8.8.8 driver board
- it so cool there is all this comp science going on.
jh
- What are you up to with that?
- Yeah it's really happening. 
- I see Ken made you an admin of Minimalist Computing as well.
- I'm trying to just get more done in the programming side because I'm not really that deep into the hardware. 
- Still needing to get a working Forth for the Southern Cross

sj
- i didn't know that. thanks Ken. 
- the 8.8.8. driver 512 led control

jh
- Just checked again. Huh sorry. I thought I saw your name there. it was a mistake. I guess I was looking at the TEC group
- And led cube? Ok
sj
-cube of fun. yes. will post soon
jh
-Awesome!

jh
- I can imagine Chuck M is not at all interested in 8 bit systems. 
- He's not even interested in standard Forth but his more recent dialect. 
- Forth is really most comfortable on 16 bit and up (he designed it on a 16? bit minicomputer originally).
- Never the less it's great that he replied to you.
- zoom for forth group; There will be two hours of presentations (I'm not sure what will happen this time because of Chuck) 
- after that it's informal chatter but I know it will be very late by then (1am) 

sj
- 8 bit is still good and let's face everything else builds on this foundation. 
jh
- I'm still working on my Zedforth version. It's progressing well but I've been given a big job at work which had consumed all my free time. 
- Hopefully I'll have more time in a week or two.
- I will continue documenting, something I started with Firth but you will have a better Forth to learn from with ZedForth. 
- It should end up a lot faster too.

sj
- was looking at https://github.com/jhlagado/zedforth there is no main.z80 file
jh
- Yes it's not finished yet. The only way to run it is to run the tests. 
- I'll create main once everything is in place. Still missing a lot of the interpreter.
- This is Test Driven Development. 
- Write a test for a piece of functionality which fails (because it doesn't exists yet) 
- and then write as much of it as needed to make it pass. 
- Then write another test... repeat.
- It builds up code, that this better tested, and needs less debugging to get it working. 
- I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). 
- You can understand the tests. They are in files ending with .test.z80


```
_test
.... Some code you want to test here
_end
.... Some code that pushes values on the stack
_expect "error message if test fails"
```
 
- The test runs and leaves some items on the stack. Calculates a checksum.
- The next bit pushes the values that the code is expected to leave on the stack. Calculates a checksum. 
- If the two checksums don't match then abort and print the message.
- Otherwise run the next test.
- The checksums are a number that represents the values pushed on the stack and the number of items pushed.
- Feel free to ask any questions you might have. The documentation is out of date.
- The main thing is that the z80 stack is used for data (not addresses). 
- The return stack is pointed to by BC' (the alternative BC). 
- I use BC' DE' and HL' heavily for execution.
- Meanwhile I use HL for the top of the data stack (saves unnecessary pushes and pops). 
- IX, BC and DE are spare. 
- I use IY as a fast way to jump.

jh
- Zoom; I'm not sure how long you lasted. It was a bit of a train wreck for the first two hours unfortunately 
- but we did manage to get it into a proper q&a session eventually. 
- I was a bit annoyed at the beginning tbh. there will be a video uploaded in a few days

October 10

JH;
- https://youtu.be/zMfdef-nYGY
- GA144 Powered by Lemonade-Bleach Battery
- This is Chuck Moore's last Forth chip, the GA144. 
- It's so low powered you can run it from a battery made with lemon juice and bleach.

5 Dec 2021

jh
- Hi Stephen!
- Mint is going to rock the TEC-1. or at least I hope you'll like it.
- It's very close to complete and should run on a classic TEC-1 even without a 6850 ACIA

sj
- HI, wow that's good news, rock it!! you guys work so quietly, i feel like no ones doing anything, but it's not true. 
- High compliments to you and the teams doing all this. 
- Will be splendid to read the details and i am behind any effort to spread the news.

jh
- Yeah we've been pretty quiet. 
- I know Ken would have liked to post something but I told him to not make any announcements until we have video proof of it running on the TEC. 
- Hopefully we can get people interested enough to try it. 
- It's kind of a TEC-1 exclusive right now 😂 
- but obviously it can be made to work anywhere.
- It fits in just 2K and you can imagine how much squeezing I had to do to get it to fit! 
- I think it's going to pretty fast and will run with Bit-banged io. 
- Craig is working on that part of course. and Ken Boak.
- We are working on the documentation. 
- https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md
- Ken B did a great first draft but we are now working on better examples. 
- I think this current document just shows you the basics of stack manipulation and arithmetic 
- but now I've got Ken working on practical projects and the result is getting better.
- GitHub - monsonite/MINT-Documentation
- My contention has always been you need to use the language in order to understand it.
- Yes otherwise you're just narrating a language specification.
- The Mint language as you know started out as Ken's little language, 
- but I've basically taken over the entire project and turned it into a very cut down Forth. 
- I used my experience implementing Sandor's STABLE language to fix the original MINT 
- but all the really good ideas come from my experience in writing Forth systems. 
- The result is pretty impressive. It even comes with a few things that Forth doesn't have out of the box like arrays. 
- It's a batteries included language. 

sj
- cool, have u been inspired by APL style ?

jh
- I confess I still need to study APL 
- but I have been inspired by other array processing languages 
- so it's easy to write, reduce, map and filter routines.
- You can see how to reduce an array here 
- https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md
- Yeah I feel APL has a passionate following like other unappreciated but powerful languages. 
- I need to spend some time with it eventually

sj
- i have a copy of the apl 8080 source code, off then net.
jh
- Hmm ok I can read 8080 or at least I used to be able to! It's my first microprocessor

sj
- i want to bridge the analog computing gap as well, B Ulmann does great things.
- this is exciting; have to match the projects to the new MINT and explore the project universe

jh
- You know Bernd wrote his own APL style forth language
- I feel this is the right combination you've been looking for. 
- To be honest i think it's better than Forth at least as a the starting point. 
- I still need to make it more powerful to handle bigger projects
- At this stage with the 2K limit I had to leave out some features. 
- I'm working with Craig to then design it to work with 8K. 
- Then I think it will be very capable. 
- Even now there are parts of it that are written in Mint itself. 
- The text line editor and the backspace handler is written in Mint 😅
- so right now mint can do prog, drive and read ports etc
- You can do anything that machine code can do including accessing all the TEC-1 hardware
- right now u could burn a rom drop it in and bang to port 
- That might make exploration of hardware easier, even if you end up rewriting it in machine code after prototyping in mint
- To output a byte to port one you go: 
```
> #FF 1 \O
> #FF 
```
is just hex notation. It could have been 
```
> 255 1 \O
```

- bit bang port talks to the terminal, Craig has all the details. 
- It seems pretty straightforward code though. 
- Less than 200 bytes for bit banging. Even less for 6850. 
- It requires a 4mhz crystal try be accurate.
- And it talks at 4000 baud. You can go faster with the chip /4800 baud
- as long as u got the right baud crystal i think its just a divisor
- It's basically whatever Craig did on the original Southern Cross.
- It doesn't use interrupts so it's more limited 
- but it's amazing that it works as well as it does.
- With an interrupt driven acia you can paste text into your terminal program and the TEC can receive it as fast as you can send it. 
- With bit bang you paste with a delay in each character but it actually works just fine apart from that.
- So you can edit your program on your laptop and use cut and paste to get code sent to Mint.
- the delay is a terminal feature. 
- use Tera Term - Terminal Emulator for Windows
- https://ttssh2.osdn.jp/index.html.en

JH
- Yes I wanted you to know first what's planned. 
- I think we will have a ROM ready shortly so the plan is to announce in December. 
- Sooner the better but Craig wants to get some issues fixed on his 6850 board.
- Yeah I want it to work. It has automated tests so I'm pretty confident it will work. 
- It means I can refactor code without fear of breaking things without knowing it.
- It already runs in asm80 of course. You could try it out there 
- https://github.com/monsonite/MINT
- You just import the repo into asm80 and emulate the file TEC-1ROM10.z80
- Apparently the word "refactor code" was not used before the forth community coined the term in the 1980s. 
- It's very mathematical of course but programming with a stack is very similar to doing algebra. 
- It's a common term in software engineering.

```
> 1 2 + .
> 00003
```

- I would have preferred to drop the leading zeros.
- This is Ken's code. One day I'll fix it so it just shows 3 😉.
- No dictionary so it's just all the symbols plus many alt combinations
- To count to 100 
```
10(.)
```
- They at least start aligned like hex numbers do
- With nearly nothing spare any improvements will have to wait
- The README has the whole language in a table
- You declare a definition but can only use 26 upper case letters
```
:A hello World ;
```

- Yes think of it like a zx81 basic but in 2k instead of 8k, 
- And faster I think. More like a Jupiter Ace but 2k, Did I mention it was 2k 😅, 
- I think you will have an easier time reading and understand this code, 
- It's way simpler to read (and frankly develop and debug) than Firth 😍😍
- If you define a few definitions you can list them by pressing crtl-L
- You can edit an old definition with ctrl-E, 
- It will ask you which letter to edit, You can use all the lower case letters as variables. 
- Many commands are accessed by a 
```
> \   
```
- You can see the state of the stack with 
```
> ctrl-P
```
- Honestly Stephen I think any feedback you can give would be a big help
- I try to keep the README up to date. The documentation might lag a bit but it's pretty good
- Just allow some time to get it. The great thing is that you have these variables a..z to use 
- so you don't need to do as much stack juggling as Forth
- A secret (less documented) is that you actually have \a..\z to use as well so that's 52 variables
- I used a symbol to mark a character following
```
:A ....... ;
```
- I could have said
```
:<char>...........;
```
- You can run the definition by using \G

- ?A\G would do the same thing as simply A
- Yeah I think the wording needs correction.
- I use the word opcode but there are user defined definitions and built in operations. They are both a single character

sj
- i trigger on opcode as z80 , its mintcode, 
jh
- I'll probably call them operations, 
- But getting the language right is certainly an issue. No I appreciate it. This is exactly the time to all questions. 
- Better now than once you've learned and memorised ask the WTFs 😂
- Because everyone at this stage is a noob. There's a lot that will be familiar but the syntax is new.
- also 
```
"
```
-  means duplicate the top of the stack. 
- Why? Because there are two ticks side by side
- In forth that's DUP
- this
```
'
```
- means drop the top of the stack. Why because it's a single tick by itself.
- That's DROP in forth.
- Yeah most are ok once you've learned them. They make sense like 
```
& | ^ ~ for. AND OR XOR INVERT.
```

- There is a weird one that I will blame Ken for 😂 
```
{
```
- means shift left and 

```
}
```
- means shift right.
- You get used to it. Most things are learned quickly. 
- `(....)` is a loop. You put a number at the start.
- But a loop that goes only once it's like an IF THEN. 
- So if the number is 0 that's considered false and the (...) Won't run. 
- If it's 1 it's considered true and runs once.
- Read the documentation I linked to earlier 
- https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md
- The README is a very brief summary the documentation is like 9 chapters so far.
- This is like a tutorial. I think it's good, Ken did all the work. 
- I just think it only scratches the surface of what you can do with Mint 
- so we are working on much deeper examples than the see here.
- bug free ? I think so, but it's not very tolerant of user errors right now so it can crash. 
- For example you can crash it with a ; if there's not a matching : 
- catching errors takes space so not needed if u know what ur doing.
- But I don't think there are actual bugs. That's what my tests are for.

sj
- maybe write a program in mint to check your mint program. 
- I would like to make things nicer. Crashes are not good.
jh
- lets call it "Mint Lint"
- I think I will have space after I optimise the code. 
- But I'm resisting the urge to rewrite it from scratch right now. 
- Too many Forth rewrites...I need to release version 1.0 before looking at that.
- True id like to write most utilities in Mint.
- You will see a file there test.z80 it has a lot of tests.
- You can learn Mint by looking at it BUT unfortunately the assembler forces me to write \ as \\ .
- so you need to remove the second \ before typing the code onto the MINT command line.
- So you can do an array of 16 bit values by simply typing [ 1 2 3 ] 
- Mint will allocate the array and return a pointer to it on the stack and the length.
- You can declare a byte array by doing \[ 1 2 3 ] and it returns the address and length in bytes.
- That's pretty powerful for a simple language. 
- I want to do strings as well but ran out of room. Next version.
- But you can print strings of text by typing hello, That's the backtick ` not ' .
- So anyway that's a lot to take in right now. Do feel free to ask me any questions, 
- I'd appreciate any time you put into it.

### SJ and CJ

sj
- mint nice work

cj
- My job is getting it to run on the TEC/SC so I have to learn how to program it myself, 
- I'm not a Forth guy either so it's going to be a steep learning curve! 
- I think Ken and John have squeezed a lot into the 2k space of the original TEC ROM.
- Yes, It only runs through a serial port, 
- The whole idea is to get it to run on an old TEC-1, 2k rom 2k ram.
- Of course you need to add a serial port to the original TEC, 
- it will support either bit bang like the SC or 6850 ACIA. 
- your APU board would be perfect!
- the maths chip as well so mint can do higher maths, it's all part of the fun!😂😉
- we will have to do a mod on the TEC board to gain some IO, I will talk to CH and get his thoughts.
- I am about a day away from trying the APU, so don't get too excited about another rev until we get it fully working!

11dec2021 
SJ and JH

sj
```
56000 44 / .
00032
.
01272
```
- hi what is the 32 ?

jh
- I'm not sure if it's documented well but it's the remainder, 56000 modulo 44
- Sorry I meant to type more and got distracted. 
- So the / is really "/ mod" and it returns two values. 
- If you just want the whole number division you drop the modulus part.

```
56000 44 / 
```
- If you want just the modulus you swap the results and drop the division part
```
56000 44 / $
```
- This means that every division is basically a fraction 
```
56000 / 44 = 1272 32/44
```
-No floating point arithmetic but no loss of accuracy either. (apart from 16 bit accuracy)


16 dec 2001

sj and jh

sj
- HI. sorry to distrub in day time, quick ques, is it time to burn a rom from git/mint and try in tec1-d ?

jh
- Hi Stephen, it's a little early because Chris is still working on the low level routines 
- and hasn't merged them back to the main repo yet.
- I think the place to look right now is https://github.com/crsjones/MINT where there is working code for the TEC-1F
- GitHub - crsjones/MINT: 
- You'll need a bit banged serial connected to the TEC-1D, 
- you can probably then run Chris's serial monitor. Once that is going Mint should drop in just fine
- We will be making a release shortly with everything in one place
- Hi Stephen, we have put a fork of Mint and the Mint documentation into the tec1group. 
- This will be the place where all the tec1 specifics will be made available in the next few days 
- https://github.com/tec1group/MINT 
- https://github.com/tec1group/MINT-Documentation. 
- You can see an example of creating a counter on the tec1 displays here https://github.com/tec1group/MINT-Documentation/blob/main/counter.md

sj
- excellent, well done!!! am in ur debt

jh
- It's shaping up to be pretty good. I'm pretty happy with it.
- We measured some rough speeds, Mint is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see
- so for a 4 mhz clock is that like 400 kHz clock
- we need to come up with more representative programs in native and mint to get a fair comparison, 
- right now we are just doing raw loops with noting in them
- On a 4Mhz Z80 run Mint, it would be a 10th less of the speed of native, that's a guess, 
- so that means it would act like a native z80 running at 400 KHz
- Given that the original tec-1 ran at like 100Khz and Mon-1 expects that to do the music, I think we have enough speed. 😉 
- I was worried about this for a while but it seems pretty good. 
- I need to give it more realistic benchmarks though, ones with calculations before I make too many claims.
- Yeah take a look at this example because it uses a number of Mint concepts, 
- you can use the documentation https://github.com/tec1group/MINT-Documentation/blob/main/counter.md for more explanations or just ask me
- documentation: https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md
- I really don't know why BASIC was the only option back in the 1980s, 
- There was one Forth based Sinclair clone but not much else
- These days its all MicroPython but thats slow too on small machines

sj
- maybe the change was so radical, forth can look off world to the lazy eye. 
- it's a good ques. maybe the syntax put pll off. i think its super good or the lack of higherlevel maths
jh
- Yeah it's probably fell between the stools, neither machine code nor high level language. 
- The target for Mint is for machine code programmers who want to prototype quickly. 
- The interactivity and no assembler or compiler is the main selling point. 
- But you still need to understand bits, bytes, memory and ports
sj
- its perfect 😍 i want to write a sine function, or log or roots

jh
- I think you'll find it useful
- Ok let me assist you because there's probably a lot to learn for both of us.
- The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. 
- Also I though Mint is easier to use than Forth. Anything you learn in Mint can be applied to Forth however
- The best thing is there are lots of global variables available so you can get away with less stack juggling
sj
- i thought of that so many variables and forth is just a stack. 
- perhaps a first step is take all the regular forth words and line up to mint, 
- then write mint code to bridge all the gaps them build up from there; to evolv a libry

jh
- Yes. I mean you can create variables in Forth but I find variables easier especially while learning and still trying things out.
- The system is still limited though, 
- keep in mind it's a 2K language 
- but we can explore how to work with those limitations and to expand and improve them
- Tiny basic, the smallest basic is still 4k
- add more ram and u cab write more code
- it uses a heap, you don't always have the use the variables. You can create arrays of any length in memory
- Yeah a big part of introducing Mint to the TEC-1 group should be the explain how the ROM works
- trampoline; That's a definite speed feature I learned from Australian forther Peter Jackaki. 
- It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double
- But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page 
- (hence the"trampoline" which is Ken's term he learned from the Gigatron guys), 
- So you put you primitives in that first page and jump out for the longer routines
- A byte gives you one in 256 bytes to jump to. 
- You can put a routine right there or a jump. 
- Short really common routines are inlined in the 256 bytes but you can't fit everything in there. 
- So all the classics are there like dup, drop, swap etc

sj
- the classic toggle a led, what wud the mint code look like ?
jh
- If it's on say port 2, bit 1
```
1 2\O 0 2\O
```
- 2\I reads the port and puts the result in the stack
- \I and \O are examples of \ commands, that's how I expanded the vocabulary from tiny languages like STABLE 
- and made it more capable like Forth

sj
- cool.. so we can make code example retro spectivly to all past code examples issues TE10-16
- i think revisiting all past asm code proj shud be converted to mint, that will prov how good it is
- and take code expls from basic and convert to mint, or from fortran, or from python
- there is a text book on scientifc forth, thats worth conversion to mint as well
jh
- Yes exactly
- I think they would make good examples.
- A flashing LED might need a delay so maybe 😃 1000() ;
- There are some advanced examples.
- I implemented map, reduce and filter over arrays

sj
- i still dont undrsnd arrays, i know in math but not sure in cpde
jh
- I'll demonstrate. There is a lot of power in arrays. Don't worry about understanding this yet. 
- Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md
- It shows how you can do a bunch of different actions with little code
- I hope you find this useful. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. 
- So Mint is not meant to be advanced. Hopefully we can improve it to make it more useful.
- I think Craig is enjoying playing with it with his hardware 
- so I think it may work out good for a few people who like to make things. 
- I'm not expecting it to be a good success outside of say three or four people in the group.
- Anyway I'd say your interest in forth on the TEC-1 was a big part of the reason why Mint exists
sj
- really? yes i am manic for it. lol. what wud it take to get our 250 member to say wow, and get involved? have do find some outstanding project to put it in

jh
- Yes for sure. I had you in mind as my target  🎯 😉audience
- Yeah we have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it I think
- It's a lot easier for people to make hardware than to write software. 
- There are some exceptions like Brian but most are hardware first people
- You can embed Mint in your machine code very easily too

```
CALL enter
.cstr "Hello World"
JP (IY)
```

- You need Mint to be in memory but then you can have your own code in rom too
- so call mint from asm, as well as call asm form mint
- zzzz prints zzzz in Mint
- Yes to call ASM from Mint
- You could load some code in an array
```
\[ #c3 00 00 c9 ] \X
```
- That's just one way but \X executes machine code
- I'll need to check but RET returns you to Mint
- So you will find some Mint code inside the ROM
- I handled a few things like printing the stack and driving the backspace key using Mint code
- to list the words or something Ctrl-L lists the words
- You use `?` To get the address of a definition
```
:A 100 . ;
```
- ? A gets you the address of this definition
- `?A \G`  would run the Mint code at this address
- \G executes Mint code
- \X executes machine code

- There's a lot there and the documentation is still a bit basic. 
- Check the README for a brief explanation of all the commands
- But it's only 2K so you'll learn a lot just from reading the source
- I like try talk about this stuff! I'll give you time to try stuff out. I don't want to overwhelm you with too much information. But please don't hesitate to ask me any time. I can always respond when I'm free to. I'm keen to hear what you think about it.

10-4

sj
- there will be a radio project for the tec1. am cooking one
- when i bottom out with lack of skill um a coma running to ya
jh
- I haven't thought much about those stuff before the TEC-1! I used to have a CB radio
- Ok that sounds interesting. You always have things on the go
- Well definitely do it. We'll solve it in Mint

jh
- CJ is doing serious work, His really good for hardware. Yeah I think he's digging it 😄
- I think Craig wants to do the 7 segments first because it's very TEC-1
- "video" I just thought you'd like to see it working
- Hi Stephen. Just to let you know, we'll be doing the first Mint post this evening. 
- The TEC-1 Mint ROM code is already up on the tec1group/MINT repo
- I'm writing another tutorial in addition to this one, a bit more problem oriented

sj
- not coding in mint excludes you from tec-1 club, haha
jh
- That's a controversial statement! But we can do anything.
- Brian has shown the most interest apart from you. I'm going to put together more TEC-1 specific examples
- Check out the Mint-cookbook repo. Only one example in it so far but it will grow over the coming days
- Also check out the tutorial I'm writing there 
- https://github.com/tec1group/MINT-cookbook/blob/main/mint-tutorial.md
- It's slightly different from the text Ken wrote
- hi Stephen I pushed a quick fix into the repo so you should have a more stable version now. 
- The issue was just with ^P. 
- let me know if you see anything else that's not quite right
- Just pull again from github into asm80 to get the latest
- Underflowing the stack is going to cause issues with the print stack routine. I'll have to see what I can do. The problem with underflows is that the depth of the stack becomes negative. 
- Print Stack is supposed to detect negative numbers but it's not working too well at the moment obviously.
- If you treat a negative number as a positive one accidentally it's going to be a really big positive number. `-1 is $FFFF` for example
- It's good. I will see what can be done to make it more robust.
- The latest is at https://github.com/monsonite/MINT the TEC 1 group is gets synchronised manually. 
- I haven't done that yet so use the monsonite one for asm80 emulation
- I've got a few things to look at tonight. I'll let you know when I've got something worth looking at.
- OK I think I finally fixed the if...then...else mechanism which was also breaking ctrl P
- even if you underflow the stack it should still keep working (printing just => for a negative stack depth)
- So pull from https://github.com/monsonite/MINT into asm80 and continue to experiment
- As long as its the latest code, ctrl-P should work. Please let me know if you cant get it to work. 
- Also keep trying to crash the command line. It is valuable info especially if you know the steps that led to the crash. This will help me improve the robustness. Unfortunately crashes ruin the interactive experience so I'm trying to reduce the most common cases.
- The piece of code I was trying to get working is \()() .... this is the IF THEN ELSE mechanism of MINT.
- You put a condition of TRUE (1) or FALSE (0) in front of \( then you put the "then" clause and close with ) then else clause then follows between ( and ). 
- For example:
```
2 3 < \(true)(false)
true
```
- The problem I was having was that it wasn't nesting inside loops and I was using that to drive the code behind ctrl-P
- Anyway it seems to be working now. Please keep the bug reports coming they are really helpful.
```
2 3 < \(`true`)(`false`)
```
Facebook mangles MINT code but you can preserve code in messenger by starting with ``` on a line by itself and ending with another ``` on a line by itself.
```
:A 100. ;
^L
```
- crt-h is ok
- yep crt-L works
- is it up case P?
- no any case
- so you imported the repo from github into asm80 the normal way

- MINT.asm line 1257 looks like this?
```
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)
'
'''
'
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)

;*******************************************************
''''

- it's weird that it stopped working because i didnt intend that
- emulate also compiles so chnages will take
- i found the problem
- OK and you are running TEC-1ROM10.z80
- i have a TSR for APL in background i killed it
- it works now, F....
- so sorry
- ahhh was the key being intercepted?
- yep. i play with APL with that weird keyboard
- right! awesome
- Ive never done anything with APL, a project for another day
- too much to learn , ur skill level does my head in
- lol
- i like APL, has that roots feel
- yes I like the idea that its all arrays based. I feel there is something cool about that for small languages
- all the chars are weird but anyway
- so true. did crt-p went made started dumping endless 5 group numners, lol
- so is it working now
- i hit reset to stop it
- OK I need to prevent that, that's an underflow but it shouldn't print anything if the stack is like that
- doing crt-p a few times is always ok, but if doing a row of ....... then crt-p again, bug, underflow?, negative stack position?
- yes
- so me putting a long row of ....................... is digging into the negative range
- so you pushed 5 numbers, printed stack, dot printed 7 numbers, print stack. The depth of the stack \D should have been negative and the test for - - - - negative numbers should have kicked in
- try 
```
\D
1 2 3 \D
.
..... \D .
```

- Yeah so \D pushed the depth of the stack on  the stack
- yeah but you did ....... first. I agree its the wrong answer
- I was expecting a higher number so my test is failing, needs work
- Indeed, I have a few ideas, the \D should be returning a bigger negative number. I'll look into it
- not at all this has been a really interesting challenge
- also the size constraint has been very tricky. im really pleased with what i managed to squeeze in. it's fairly decent. It's got arrays
- i am stoked as well. its super excellent
- but every modification usually involves shift routines around to fit, it's better than basic, agree
- Mark Jelic remains unconvinced about it. he think its harder than assembly but I actually think is hard because he already knows this hard thing which took him years to learn and finds the simpler thing harder because its unfamiliar.
- It's the difference between "easy" and "simple". Easy is the thing you already know. Simple is the thing with less complexity.
- new stuff is exciting and the possibilities, id never trade into simple
- unless its "irreducible complexity"
- simple can sometime be hard
- I'm a big fan of simple, it's harder to reduce complexity than it is to increase it
- Learning new concepts is harder but the end result can lead to greater simplicity. It's like mathematics where someone talks about the elegant simplicity of an unfamiliar concept. It takes work to get to simple
- 250 old nerds; 50 year old teenagers 😉😆😆
- its why I still have to choose my words carefully when I talk about TE, they are deeply conservative
- frankly only a few are creative and they have taken to Mint, less than a handful
- have to crank out some project to draw it in, yeah we have to be like the magazine, lots of projects, lots of repetition; exactly!
- it will get there but it needs perseverance. I want to go bigger with mint than this group but it needs a lot of work no matter what
- My advice is to forget other languages and think about it like assembly for an imaginary 16 bit cpu
- Use lots of definitions and keep them short, like 30-40 chars long
- each definition should only do one simple thing
- it will be made up of groups of commands, use spaces to separate them when it makes sense
- Use variables rather than a lot of stack juggling, you have a..z \a..\z
- don't pass too many arguments in a definition, just 1 or 2, maximum 3. This is not C
- so this is kind of like the advice that Chuck Moore gives. The beauty of MINT and Forth is that composition, in the mathematical / algebraic sense is easier than with other languages. You can make these short reusable pieces, test them thoroughly and then just join them together like legos. I think it's extremely powerful.
- no I think the errors are correct. the emulator will be in sync with the mint engine. it prints slowly though, so I/O is much slower than on real hardware. Mint without serial i/O is very fast, so great for hardware. I'll fix the errors. You've given me plenty to go on.
- btw anything you learn in Mint will help with Forth, although now I'm more interested in Mint than Forth 😉😉
- I'll be presenting Mint to the Forth2020 group in February. with ken, u did the heavy lifting, yes, and Craig if he can stay up that late. It's tough. - It's been a great collaboration but they let me take over in the areas I wanted to take over. 
- Craig's bit bang routines made it possible for the TEC-1. Eventually I hope to get USB working my original TEC-1, but I still have some work to do on that. Hardware is not my strong suit these days 😉
 
12/22/21, 11:53 pm
- I fixed that ctrl-P issue now I think
- HI, ok ill try soon. whats the max stack depth and per line entry depth ? 
- how many characters can i send before CR? 
- to test i suppose don't test outside of capability then its not an error. 
- if a send a long string of `.....` then maybe i am making an error.
  
jh
- There's ~128 slots on the stack. 
- If you overload it you'll overwrite ROM. Not an issue for real hardware but maybe one for asm80 emulation.
- No normal Mint program will use anything more than a two dozen slots.
- The input buffer is 256 characters long. I don't currently have a limit check on that so don't go too long, it might overwrite memory. 
- I'll see what I can to fix that. i think you are popping more than you are pushing. I think I might be able to put in some protection against that when in interactive mode
- I dont check while running the program if you have popped too many, a check like that would slow things down, but in interactive mode I might check for a negative stack pointer and set it back to zero
- the tally of pop/push does it matter ? so long as stack is cleared. it's an interesting issue because people are going to do this. They don't know the state of the stack pointer.
- so how to manage the sp status ?
- its a literal stack pointer so if you pop a lot then it could go below its starting state. It could be fixed with more pushes but I think it needs to be fixed for command lines use
 
\D.
 
65532 is the correct answer above (-1)
 
MINT doesn't automatically format numbers as signed so numbers about 32000 are actually negative numbers
 
 
I'll think more about this. when \D goes into negative territory, it's basically an error state for the command line. I think it should be reset to 0 in that case
 
ok
 
When running a MINT program though I won't check it, just make sure they match
 
Chuck Moore got around this in his later forths by making his stacks circular
 
 
so it didn't matter if pushes and pops were matched.
 
so then i hvnt found an error
 
But I don't think its too hard to match them in code
 
It's a sub-optimum solution 😉 "known behaviour"
 
 
Like typing too long on a line, I think this is a bug from the interactive use perspective. So I'll fix it
 
i only did 3 ...
 
not deep
 
it's potentially a pretty serious issue
 
 
anything that pops above the stack is not good
 
'
.ORG RAMSTART
        
            DS DSIZE
stack:
dStack:        

            DS RSIZE
rStack:        

TIB:        DS TIBSIZE

            .align $100
mintVars:
sysVars:

vS0:        DS 2                ; a
vBase16:    DS 2                ; b
vTIBPtr:    DS 2                ; c
vDefs:      DS 2                ; d
'

was hoping crt-p wud be rock solid as its a checking tool to see wer ur at
 
\D is
 
 
but you shouldn't have this issue. I'll reset the stack pointer to 0 if it goes negative while in interactive mode
 
 
 
The data stack grows down like the return stack. Pop too many data items and then push some and it starts to write into the RAM of the return stack (!) fortunately the return stack is pretty large so I don't think that's a big issue but you can see that interactive mode pushing and popping needs to be made more robust
 
yep
12/24/21, 3:04 pm
 
 
OK I put in an extra check to deal with popping the stack on the command line. 
If the stack pointer goes below the start of the stack it resets it to the start. It won't stop everything you might manage to do within a single line of text but it will do a better job of keeping MINT on the rails.
12/24/21, 8:20 pm
 
Merry Christmas  , blessings to you and your family.!
 
 
Same you Stephen. Hope you have a good one.
Fri 10:44 pm
 
happy new year. u made this year awsome.
 
 
Thanks Stephen. All the best to you and your family. Hopefully 2022 will be even better!
 
yay
 
 
😂
1:24 pm
 
HI, after doing >< or = the original parameters are removed from the stack. why? is that normal ?
 
You unsent a message
 
You unsent a message
 
'
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               

'
shouldn't the second answer be 0 10 ?
2:52 pm
 
 
Can you paste that again but put ``` on a line above and ``` on a line below? that way I can be certain I got the text right
 
 
is this the text?

10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
3:11 pm
  replied to you
Original message:
HI, after doing >< or = the original parameters are removed from the sta…
yes this is normal. every operation consumes its arguments. if you want to preserve the two values you should copy them
 
to copy one argument, you duplicate it with "
 
to copy two arguments is tricky but easy to do with %%
 
% means OVER ( a b -- a b a )
 
%% means ( a b -- a b a b )
 
 
So use %% before < > or = if you want to keep the values for a later calculation. Always assume that a command will eat its arguments
  replied to you
Original message:
'
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
…
5 10 /
=> 0 5
 
this is correct
 
how many times does 10 go into 5? 0
 
what is the remainder of the division 5/10? 5
 
 
(it's the numerator)
 
 
if it goes in 0 then 10 is still left over ?
 
 
No. It's a modulus of 10. It's the top part of the fraction
 
15 10 / 
=> 1 5
 
5/10 is 0 with 5 left over
 
 
10/10 is 1 with 0 left over
 
so "left over" is not the implied meaning, its modulus used
 
confusing
 
 
Modulus is the remainder. Same thing
 
so its not even left over, it was used
 
if the division was not able to run, then what keep 5
 
why keep...
 
 
This is integer division, you end up with fractions. 5/10 gives you zero but you know there's more than zero. You can't express it as an integer but you can express it as a fraction. You know the denominator already (it's 10). The remainder or modulus is the numerator. 

The answer is X whole numbers Y modulus.

X Y/10

In this case that's

O 5/10
 
 
Obviously 5/10 can be rationalised further to 1/2
 
ok i see
 
have to think whole numbers
 
That's the complexity of not having floating point. But you get very good precision for rational numbers
 
1/3 instead of 0.33333333333 etc
 
 
Irrational numbers like pi have to be approximated by fractions
 
so we lose precision
 
no rational for pi then
 
22/7 is not good enough
 
355/113 is a reasonable approximation. With bigger numbers on numerator and denominator you can get a higher and higher  degree of accuracy
 
Ultimately floating point is just a hack  like this
 
 
Everything is an integer in computing
 
this is very interesting, have to rethink lazy notion of floating and get back to integers
 
leaving things as integers is a method i havnt got muy head around yet. due to lack of programing, hehe
 
The Z80 doesn't have a coprocessor
 
Unlike modern CPUs
 
 
Yeah. You can implement floats in Mint but it's more work
 
when i get around to doing git/tec-scope i will have to think alot about fractions to figure out the coordinate system
 
stellaris can output co ords in serial io i hope to feed to the mint ap
 
to control the motors
 
or read the rotary encoder and go back the otherway
 
i have to see how stellaris does it, maybe they are fraction codes
 
 
The alternative to ratios is fixed point arithmetic. The results need to be scaled
 
 
Floating point can also be done. Floating point is an integer part (mantissa) representing a number starting with 0.xxxxxxxx and an exponent part representing a power of 10 (or 2). It's the equivalent of scientific notation for large numbers.
 
gotchya, sorry about dum basic ques, shudnt load u with it.
 
To add two floating point numbers you have to scale them so they both have the same exponent and then add the mantissas. Ie to add 0.123x10^9 to 0.1111x10^10 you have to scale the first one to 0.0123x10^10 then add them.

0.0123x10^10 + 0.1111x10^10

=> 0.1234x10^10
 
No its all good. It comes up in forth discussions as well
 
 
In Forth there is usually a third stack just to handle floating point numbers

000000000000000

2 feb 2022
Wed 11:45 AM
You sent
hi John, when dealing with big numbers, when it exceeds the limit it rolls over to 0 again and again, is there a way to count the number of times it rolls over. with telescope code i need 60minx60secx360deg=1296000, seconds in a full revolution. if i can get the stepper motor to move a second(still too big) it wud ne a start

John Hardy
Are you talking z80 or Mint. In z80 you have the carry flag.
Wed 12:07 PM
You sent
mint sorry

John Hardy
I think you to detect for zero after an increment

You sent
ok thanks

Wed 2:32 PM
John Hardy
So yeah carry or overflow would be good to handle but there's no mechanism in Mint. 
Only something like

a@ 1+ a! a@0=(b@ 1+ b!)

Where b only gets incremented when a wraps around to zero.

Wed 4:34 PM
You sent
would a small code change to trip the flag be possible in mint?

John
I'll have to think about it. It's an error condition caused by any numeric routine. 
But for a simple increment of one, just checking for zero should be enough

00000000000000

sj. hi when u run \X how do u recover back to mint? i put in code and it goes into darkness.

jh. I will have to check but you should be able to ret to Mint

sj. do i use op code ret?

jh. I'm not sure what version of Mint you are using, But yes RET. But I changed the syntax in the latest MINT

sj. 1f ram b, orgMINT. jh.Ok, Check the README. sj.ok. 

jh.\X is deprecated, there's another way. \A to \Z are not used any more. Been like that for a few months ago I need to see what documentation i need to change. sj.what is the central source ? is it still orgMINT ? jh.Yes, Get everything from orgMINT, That is the source now. 
So for example \O is now \>

I just think you need to make sure you are using the latest. It's been stable for a few months. I haven't changed it (need to get back to it again). 
Keep me informed of your progress and problems. I'll try to fix them if they are bugs or wrong documentation. Don't use anything from monsonite or TEC1group. 

sj. in ver 1.1 u have \#0 execute machine code at address. i want to execute from array etc [ff ff c9].
jh. You could do it. Make it a byte array ie 

> \ [ ff ff c9 ]

This returns an address and a length. Drop the length and execute 

> \ [ FF FF c9 ] ' \#0


Mar 9, 2022, 10:04 AM
You sent
hi how do i read the value of registers ?
Mar 9, 2022, 10:31 AM
John
John Hardy
Hi Stephen. Mint is an interpreter so the registers are being used in various ways. So they will keep changing unless you are very careful. You can execute machine code though. You can push the value on to the stack but you need to do it with care. 

Have you tried to run some machine code in a byte array yet?
John
You can push a register pair's value on to the stack and read it from Mint later.
John
John Hardy
But I'll explain the details after you tell me what you are trying to do and what you've attempted so far.
Mar 9, 2022, 11:11 AM
You sent
You sent
will do when i get home
John
It might help if we do a video chat in the evening. I haven't been doing much coding lately but I'd be happy to help get you over some hurdles. If Mint needs some tweaking this would be a good opportunity to do it
John
John Hardy
Can be any evening
Mar 13, 2022, 3:24 PM
You sent
hi so many versions of mint. which is right version for 2k ROM tec1d with bitbang?
Mar 13, 2022, 4:13 PM
You sent
The other day my question about registers was to to do with a program that was calculating square roots I wanted to call that program but not my muk up the internal registers of mint but I haven’t quite worked it out yet because the code is not mine it’s off the Internet and it’s still a learning process for me but I thought it was rather interesting I’m trying to go to the next step in and burn rom. Chris told me not to bother with burning but rather to get the EE version which I have ordered from the Internet and it will take some time with all the usual disruptions. I love the TE1 very much and all the work u guys have done.
Mar 13, 2022, 6:37 PM
John
Best to ask Craig Jones but bitbang is turned on by changing the value of a constant in the constants file. I haven't got it in front of me at the moment but it's fairly straightforward.
John
I would suggest you create a small routine which does very little. For example adding two 16 bit numbers and pushing the result in the stack. Then it will be a simple case of swapping the adding code for something more complex.
John
Leave it with me and I'll create an example of this as a starter, then we can take your routine and set the registers as appropriate. I'll let you know when the example is complete.
John
John Hardy
Really appreciate your perseverance Stephen. Let's work together to solve this issue. The reason why I need to be involved is that there are tricks with the stack involved which i just need to work out so your routine can work from MINT.
Mar 14, 2022, 9:17 PM
You sent
hi silly little github ques. why do some folders import into asm80 and some dont. is it to do with path depth, or a permission thing?
John
John Hardy
As far as I understand if ASM80 doesn't work with folders at all. It imports folders but turns them into files which is useless. so I think it's better to just import repos that don't have any folders in them
You sent
so it can only access root level at destination
You sent
i see
John
John Hardy
Yes. I don't use folders in MINT just keeping everything flat
You sent
the notes suggest got to mint-builds, pick the one u want then import, when u do this it fails, then a newbie out there has to convolute a way to get all the files across, this shud i suppose be more tidy . wud be nice if within asm80 can call a source ?
John
John Hardy
I think Craig Jones can help better in this area. I haven't run MINT on TEC-1 hardware yet. Only ASM80 using the 6850 emulation. Craig has run it using a TEC-1 with bit-banged serial.
You sent
ah there a local file beta system that seems fine
You sent
am whating on a uv eraser for the roms and some EE roms, soon mine will bootm1.1
You sent
mint 1.1. .. have u stopped development on it for now ?
John
Yes for now
John
John Hardy
So it's stable
You sent
i did a ctrl-d today and it hangs. i ment to do ctrl-b for base
You sent
i shud not send any illegal input
John
Ok I'm not sure. Anything else should have caused a no op so I'm not sure what happened. The system should be robust against this sort of thing. So consider that a bug
John
John Hardy
Ctrl-d should do nothing
You sent
i am embarised to find bugs
You sent
i love mint
John
John Hardy
Finding bugs is useful testing. I'm embarrassed that I put the bugs in in the first place 😂
You sent
😆
John
John Hardy
The tricky part is the 2K means that any code change requires code shuffling to make it fit. Its very very tight
You sent
thats a miracle and super useful
John
John Hardy
It does a lot in other 2K
You sent
it does
You sent
Cramming for maths stuff like log, roots, sin etc is out if the ques and more string manipulation
You sent
more maths...
John
Yeah I think about 2k would be needed to add real mathematical routines to Mint
John
John Hardy
You can do anything with more ROM
You sent
so true. but 2k is a landmark!!
John
John Hardy
Tiny BASIC does less and requires 4K
You sent
mint is way better!!
You sent
or forth
John
John Hardy
Yes. With more ROM I would use it to implement Forth. Mint is a bit simple and harder to read. But I think it would be possible to make a more friendly language which was still tiny
You sent
Sounds awesome. The camp is still split between 2k tec1 or modding it and the SC-tec1
John
Unfortunately it's still locked to the Talking Electronics stuff which was never intended to be so limited
John
John Hardy
I'm more interested in innovation and so is Craig. I couldn't care less if JMON does or does not work. Its a curse
You sent
lol, it had its time. ur right innovation is needed and is coming slowly.
You sent
ques
You sent
? \< 80
You sent
this would take input from a port is is \< enough
You sent
or is ...
John
John Hardy
80 \< I think
You sent
and the ? is input from keyboard only
John
John Hardy
I think so. I made this changes in 1.1 I'm a bit vague because I need to look

But yes ? Gets input from keyboard \< reads from input port
You sent
You unsent a message
You sent
these \< \> are on and off the stack then
John
Yes 

xdata xport \> 

outputs xdata to xport

xport \< 

Reads from xport and places the data on the stack
John
John Hardy
Everything uses the stack
You sent
yep
You sent
there is a lot of explanation missing in the chapters. can i help with it?
John
John Hardy
YES!
John
John Hardy
Ken Boak has lost interest in it particularly the newer stuff I added. He mainly wrote about the arithmetic stuff which is fairly straightforward. Anything starting with \ is kind of "new" and not really covered by his documentation. That's why I started the cookbook but it's incomplete as well
You sent
so i shud find the gaps and make a list then ask, ur answers then i write up
John
John Hardy
Sounds like a good plan. I can add you as a contributor to the orgMINT repos. You are in the best position at the moment because you are trying to piece it together and get it to make sense. I'm both too close and (lately) not close enough. 

All of us are motivated by interest. I haven't done that much in MINT because interest in it has been low.
You sent
i am very keen
You sent
ill stick with it
John
John Hardy
That's great. I think that a language like this is better than machine code and could go somewhere. I'm keener if you are
You sent
when i get over the curve i will pump out projects with it
You sent
and pull in small asm fragments as well
John
John Hardy
Excellent. Yeah I would like to assist. It works make a much more polished product if we can fix the problems as they get found
You sent
ok this is my 2022 commitment
John
Yeah integrating fragments of z80 is a very valuable feature of the language
John
John Hardy
😄 it would be good. I know Craig would like to take it further
You sent
am glad and he is a commited dude! i have 437 github ideas i want to all roll over into mint +hw projects
John
John Hardy
As you know Craig is a really talented. I spent an afternoon with him at his place a while ago. A really top bloke.
You sent
i got that feeling too, he has been helping me every other day when im stuck! top guy. the group has talent too, but like u said it depends in interest levels
You sent
Craig has taken my tec-apus miles ahead, he is smart
You sent
thanks for thr chat. back to study
John
John Hardy
Ok chat again soon
Fri 2:01 PM
You sent
short ques ; sQ
You sent
can u give me example of \_ pls
You sent
'> :A 10 5 > ( 4"*.) ;                                                         
A 

00016                                                                         ctrl l  
=>                                                                          >  

:A 10 5 > ( 4"*.) ;'
You sent
can the prompt appear over the output so can reedit the line?
You sent
i shud ask. one example of all comnands pls. especially after the changes
Fri 4:06 PM
You sent
if you have time i need a tutorial will u pls
Fri 9:01 PM
You sent
tab hangs mint
John
Sorry I've been busy today. I'll take a look. I think tab is supposed to do something so that's a bug
John
I will respond in more detail shortly.
John
What do you need in the way of a tutorial. I agree there are relatively few examples of some features.
John
\_ may be experimental. I need to check to see if it works. The idea is to use it to terminate the execution of a loop
John
I need to check it but I think it terminates the command you are in even if it's from inside a deeply nested structure.
John
John Hardy
Its conditional so it terminates if the top of stack contains true
Sun 3:28 PM
You sent
in file changes.md, Stack Operations
Symbol	Description	Effect		
~	rotate the top 2 members of the stack ROT	a b c -- b c a	new name	was \R
You sent
it still rotates top 3
You sent
maybe it shud say rotate top 3 not top 2; typo ?
You sent
\#5 and \> do the same thing,  waste code space
You sent
\#4 and ctrl p (notes say uppercase P) both do same, waste code space
Sun 8:14 PM
You sent
entering : or ; with crlf echos crlf and cant do anything until hit ctr - p or ctrl-l to break out back to prompt
Sun 8:32 PM
You sent
with /
You sent
2 2 /..
You sent
0000 0001
You sent
4 1 /..
You sent
00000 00004
You sent
is that right
You sent
2 2 /
You sent
ctrl-p
You sent
00001 00000
You sent
i guess thats ok
You sent
with >
You sent
i think the stack retreaval is back to front
You sent
if we say 3 4 >.
You sent
thats like 3>4 = 0 false
You sent
but when we put 3 4 on stack it looks like 00003 00004
You sent
so we call >, then it fetches forst value off stack 4 then > the fetch 3, answer 1
You sent
what do u think?
You sent
same for -
You sent
stack recall is reversed
You sent
3 4 - .
You sent
65535
You sent
retreve stack is 4 3
You sent
why need ^H when we have backspace key already ? wasted code bytes
Sun 10:43 PM
You sent
have sent a link in ur email to spreadsheet
Sun 11:17 PM
John
John Hardy
~ should say it rotates the top 3  items
You sent
hi john
John
John Hardy
Hi I'm going through your comments
You sent
i have been pumping it into a spreadsheet also
John
John Hardy
Ok that's helpful
You sent
https://docs.google.com/spreadsheets/d/1uoJT1DG8Mu-oMqlK1f7USof6CF3R0vvWduXqJm4WmjY/edit#gid=0

Google Sheets - create and edit spreadsheets online, for free.
You sent
u can also edit it
John
^H is literally backspace in ASCII so it's not wasted
John
John Hardy
Thanks
You sent
ok thats good
You sent
u said avery byte counts
You sent
^ and ctrol are not the same
John
John Hardy
Yes I'll look at any savings, if you see functions duplicated they probably aren't wasting space, just both pointing to the same code
You sent
ok
John
John Hardy
^H is a convention meaning control H... I agree that's confusing. I'll avoid using that in the documentation
You sent
cool
You sent
has \\> become \>
John
\\> is not valid
John
Maybe an error in the markdown
John
Its \>
John
John Hardy
Which means OUT
You sent
You sent
maybe .md error
You sent
yep
You sent
\> is output
John
Yes it's an error good catch
John
John Hardy
Yes
You sent
there is a lot of work to do
You sent
all fun
You sent
can u access that spread sheet link?
John
Hehe yeah errors in markdown are a problem. \ already has a special meaning in markdown who is why the can be confusion
John
John Hardy
I'll try it now
You sent
ok
You sent
yep
You sent
i can see ur boc moving
You sent
box
John
Yes I can edit it
John
John Hardy
I'm just using my phone but it works fine
You sent
i keep working in it and u can mark my homework, lol
You sent
or add examples if missing
You sent
mint is hot!
John
John Hardy
Thanks Stephen I will go over each one and confirm if it's expected behaviour or not
You sent
ok
John
John Hardy
I'm glad you're using it. That's gratifying
You sent
i will use it alot. alot of projects lined up
You sent
i have seen the speed reduction so pulling asm code will still be needed
You sent
mix of both
You sent
mint works really well
You sent
amazinf
John
John Hardy
Yes it's about an order of magnitude slower
You sent
4mz to 400khz?
John
Which is ok for an interpreter but eventually it needs a compiler
John
John Hardy
Yes
You sent
mmm compiler. thats interesting
You sent
forth inc do that and any code not used gets stripped
John
John Hardy
Its still fast enough to scan displays but yes it would be possible to expand the code into machine code
You sent
expanding does that means faster ?
John
John Hardy
It will generally be larger but each instruction would be faster. Mint is small but each instruction runs 10 times slower due to the overhead of the interpreter
You sent
ok.
You sent
so mixing mint with asm is still ok ?
John
John Hardy
Yes I think it's desirable to use machine code for performance critical sections
You sent
thanks
You sent
i dont understand arrays []
You sent
[ ]
You sent
i make an array cant cant see it iwth cntl-p
John
John Hardy
Ok they are integer arrays. You probably want byte arrays \[ ]
You sent
[ 1 2 3 4]
You sent
ctril-p
John
John Hardy
When you create an array you get it's address and length
You sent
3378 00004
You sent
ok
John
Ctrl-p won't work, it's not on the stack
John
Just the pointer
John
John Hardy
And length
You sent
so i can @3378
John
[ 1 2 3 ] ' @ .
John
1
John
That's from memory
John
John Hardy
I haven't tested it but something like that should work
You sent
' is drop
John
John Hardy
Yes, we want to get rid of the length
You sent
so drop fetch display
You sent
ok
John
John Hardy
Drop to get at the pointer
You sent
ok
You sent
does @ need a suffix value?
You sent
@	FETCH a value from memory
John
John Hardy
It just reads the integer value at the address.
You sent
so 20(@.) dumps 20 locations
John
John Hardy
20(\i @.)
You sent
i did 200(@.) and it crashed
You sent
lol
John
John Hardy
Not sure why it would crash bit consider that a bug
You sent
\i loop counter var
John
John Hardy
Yeah, the loop counter var needs to be added to a pointer to be useful
You sent
my heads spinning. wow need lots of exaampls
John
John Hardy
I have some on my tests
You sent
can u expand on \i
You sent
ur test ok
John
John Hardy
It would be good for you to learn how the tests work
You sent
ok
John
John Hardy
So \i is a pointer to a variable in the loop
You sent
were are they? files ?
John
You'll see them with the extension test.Z80
John
Wait a minute
John
John Hardy
https://github.com/orgMINT/MINT/blob/main/test.FAST.z80

GitHub - orgMINT/MINT
You sent
there are a few test
John
John Hardy
Yes I think this one is the most basic
You sent
so u got the test then the answer
John
John Hardy
Exactly
You sent
so for the dummy i just need the explanation when stuck
John
John Hardy
Note that \\ means \ because of the assembler
You sent
ok
John
In the tests
John
John Hardy
So you have a lot of examples here
You sent
man alot
You sent
wow
John
I used $22 to represent the ASCII for ' .... Again because it's the assembler
John
John Hardy
So $22 means drop
You sent
ok
You sent
u wud think ascii is displayed or interptd the same
You sent
nope
John
Its the way that the assembler handles strings which is not sophisticated
John
John Hardy
My tests are Mint code stored as assembler strings
You sent
$22 only used once
You sent
db
You sent
u r a genius
John
John Hardy
db is assembler for define byte
You sent
so need string dorective
You sent
directive
You sent
ds
You sent
cstr
John
John Hardy
Define space
You sent
ill stop guesing
John
You tell it how much space to leave
John
Cstr defines a C string with a 0 at the end
John
John Hardy
A null terminated string
You sent
u didnt used ds
John
John Hardy
No but you'll see it in other files. Like ram.z80
You sent
ok
You sent
ram.asm
John
I use it to declare space for stacks and things
John
John Hardy
Yes correct
You sent
my god i am a baby compareed to all this
John
I only use z80 extensions on files i want to run
John
John Hardy
You'll learn some neat things in here 😄
You sent
but  u call in any extension into a running .z80
John
Some are straight from forth
John
John Hardy
Yes correct
You sent
i see
You sent
its amazing how much work went into asm80
John
I found this as convenient when I accidentally run an include file, it creates a mess of unneeded files to clean up.
John
John Hardy
Its brilliant. There's nothing else as good
You sent
wow
You sent
so u have the main.z80 and everything needed is called in, whats not get left out at compil
John
Yes that's right
John
John Hardy
And the tests all run too so they have a z80 extension
You sent
ok
John
I am very keen on the tests, they kept the proving that the code works. I could never interest ken in learning about testing
John
Ken B
John
John Hardy
But they are essential in any assembly project
You sent
so it a quick way to test after every mod to make sure nothing is broken
You sent
cool
John
John Hardy
Yes it is the way a complex system like this can be kept going
You sent
nice
John
John Hardy
They aren't perfect or cover every case
You sent
ques on labels
You sent
a.....z
You sent
when \a....\z is an extra 26
John
John Hardy
Yes
You sent
but some are already reserved
You sent
\a
\b
\c
\d
\h
\i
\j
John
Correct
John
John Hardy
The rest are available to use in your code
You sent
and can make more like \\a.....\\z
John
John Hardy
No
You sent
it said u cud in the notes
You sent
or thats a .md error
John
John Hardy
In think it's a typo
You sent
ok
John
John Hardy
Its annoying that so many \ errors crept in
You sent
ok
You sent
so \a is just like a just exptra
You sent
same for \A....\Z
You sent
extra
John
John Hardy
Yes
You sent
ok
John
John Hardy
\A ... \Z are currently unused in MINT
You sent
why did u make \#1 2 3 4 etc
You sent
\#2
You sent
\#3
You sent
etc
You sent
like \#4 is same ctrl-p
John
It was only for low level operations
John
John Hardy
\#4 is used by ctrl-p
You sent
so code can call it not human kb
You sent
i see
John
So I see the \# numbers like operating system calls. Low level, speciality use only
John
John Hardy
I wanted to free up \A...\Z but I don't have any uses in mind
You sent
why not use duble letters, AA AB AC...
You sent
BA BB BC
You sent
or that breaks the quck ascii scan
John
John Hardy
Its a good question
You sent
an option for later
John
John Hardy
I think the language could be made much more readable like that I just haven't decided on the direction yet
You sent
ok
You sent
i need to practice arrays  and loops alot, i thnk that will make most of the code and i love the factoring
John
John Hardy
Yes you'll see some examples in  test.FAST.z80
You sent
ok
John
John Hardy
They are certainly the trickiest to understand
You sent
ok
You sent
\@ how to use it
John
John Hardy
Its a byte fetch
You sent
is it a hex address
You sent
fetch from memlocaton
You sent
or a label
John
John Hardy
Fetch an 8 bit value
You sent
\@ 0cff
John
Whereas @ will fetch a 16 bit value
John
John Hardy
If u use \@ it will only return the lower byte
You sent
what value do u write After@
John
John Hardy
You don't write anything after @
You sent
note say -- val
You sent
-- is a value ?
John
John Hardy
Not sure I understand
You sent
-- means "becomes"
John
John Hardy
Yes
You sent
am confiosyed
You sent
ok
You sent
@ then -- val
You sent
i see
John
John Hardy
Yes a b c -- b c a
You sent
how wud i use @
John
John Hardy
Before and after
You sent
i see
John
John Hardy
1000 @
Return the 16 bit value at 1000
You sent
1000 is the hex addrs raw
John
John Hardy
Decimal
You sent
defallt dec
John
#0800 @
John
John Hardy
Yes
You sent
ah1!
You sent
i se
You sent
see
You sent
i confused between mint memory and real raw memory
John
John Hardy
#0800 \@

Return the byte at #0800
You sent
one is virtual other real
John
John Hardy
These are all the same memory space, you can treat them the same
You sent
so when we shuv dec in to a or b etc we dont know where it is and dont need to
John
John Hardy
True, in variables you don't care where they are
You sent
! a
You sent
how do i know where is a
John
John Hardy
you need to know where the variables are stored
You sent
maybe need a ctril-someing to display the values stored in a...z
John
John Hardy
Yes good idea
You sent
is it ?
John
John Hardy
Look in ram.asm to see the layout. You could write a routine to do it. I didn't add it for no good reason I can remember
You sent
ok
You sent
there is no code in ram asm, space holders
John
Yes
John
John Hardy
You can't fill ram from the assembler
You sent
?
John
John Hardy
The assembler writes to a ROM
You sent
cant concatentate ram to rom i see
John
John Hardy
It can't define data in ram but it can decide where things will get read and written
You sent
this is the realestate
John
John Hardy
Yes
You sent
is ee
You sent
see
You sent
how to use ?
You sent
read a char from input
You sent
is input a port
You sent
or kb
You sent
etc
John
It will wait for the keyboard
John
Serial I meant
John
John Hardy
And put the char on the stack
You sent
i have a telescope project where i will add a second serial port so i can run x.200 protocol, its just a dumb asii control like gerber numbers. how will i refernce ? to the second or even third port. i figued i can add even a total of 4 bit bangs to the tec1
You sent
i will need the second serial so i can read the x and y encoders
You sent
maybe ass some more code into the core of mint
You sent
add
John
John Hardy
Right now ? Is connected to the getchar routine written in the lower $100 of ROM
You sent
so i need a getchar2 linked to another port number
John
John Hardy
I agree, you can customise Mint
You sent
so wont be hard
You sent
but i habe no idea hahah😂.
John
Yes the current approach is the simplest one possible so it can be made more sophisticated. Mint can be adapted
John
John Hardy
You probably need to talk to Craig about this detail
You sent
ok will do
John
John Hardy
I'm going to have to sleep now though
You sent
me too ur help is SUPER thank u for helping a dummy
You sent
u are top man willlove to meet u one day
You sent
and Craig and more
John
John Hardy
Yes I would like that too.
You sent
thank u John
You sent
good nite
You sent
am still here
John
When we move around more let me know if you are even in Melbourne and I'll do the same
John
If I'm ever in Queensland
John
John Hardy
Good night
You sent
good n
10:39 AM
You sent
idea
You sent
propose
free up ctr-p for somthing else
ctr-l \\listing all in one hit


=> 00002 00003 00004
                 
:A $ " { . ;
:B 5(A);             
4 a! 5 a! 12 z! 13 \c!

  


ctr-l

=> 00002 00003 00004
:A $ " { . ;
:B 5(A);
a 00004 b 00005 z 00012 \c 00013
1520   

\\ the last is memory left
11:05 AM
John
John Hardy
Well that's different from the way it works. Sure I can show the stack with a listing of the definitions.

The last line is not a definition and doesn't get stored after it's run.  It gets thrown away.

In my opinion a program is only the code stored in a definition. The rest are commands used to run definitions and these are not stored
John
The last line I'm referring to is 
4a! 5a! ...Etc. 
I consider this a command not a definition
John
An immediately executed command
John
John Hardy
So to be clear, a program is a list of definitions. You can run a program by executing a definition. If you want to add command code to your program, put it in a definition
You sent
i thought lower case a to z was variables and uppercase was command. i stand corrected.
John
Ok maybe my terminology isn't clear.
John
There are immediately executed things and stored for later things.

Definitions do not immediately execute they just get stored. Everything else is immediately executed. The immediate stuff is not part of the program
John
John Hardy
A program is a list of stored definitions
You sent
so a b c is more than a memory location
John
John Hardy
I mean that when you do this 

100 a !

You are not adding to the program listing you are just updating a variable

If you do this

:M 100 a ! ;

You are adding something to your program. To run it you have to execute the command M
You sent
aha
You sent
so will the idea to get a group list with crr-l work? or is bad idea bcoz its in flux
You sent
a ir b can change during execution
You sent
or
John
John Hardy
Its just a design decision. You can't list these immediately executed command because they aren't stored anywhere after they are run
You sent
i think i get it
You sent
so i but 4 in to a! then run A then a! is destroyed
You sent
put
John
I can explain it this way: when you type a line of text in it gets stored in a buffet. It then is executed and the buffer is reused
John
John Hardy
Buffer
John
John Hardy
If while executing this buffer it reads a : it knows that it's a definition. It reads the next letter let's say it's A , it remembers this and copies the rest of the definition to somewhere in memory . It stops copying when it sees ; now you have a definition stored for A which you can run later. The buffer is then reused
John
John Hardy
So : is a command but it's effect is to store something and not run it
John
John Hardy
So I consider a group of stored definitions to be a program and control L lists these stored definitions. There's nothing permanent stored in the input buffer, it's always being overwritten.

What you are thinking about is keeping a history of past executed lines. This would be possible (think of how you can bring back of lines from the Windows command prompt) but I haven't implemented this. I thought it would consume your limited memory too quickly. It could be done but I think stored definitions are the things you need to store, not transient commands
You sent
ok thanks makes sense
9:10 PM
You sent
You unsent a message
Write to John Hardy

```

You sent
You unsent a message
You sent
:A 2 1 > a(x);
You sent
4 a!
You sent
A
You sent
wow alot of xxxxxx
You sent
maybe bug? i wanted to loop and print 4 of x
You sent
xxxx
John
Not a bug
John
:A 2 1 > a@ (x);
John
John Hardy
You wanted to loop the value in a instead you looped the 16 bit address of a
You sent
omg. sorry
John
John Hardy
It takes a little getting used to. It's the same as Forth
Tue 4:55 PM
You sent
i thought a@ would have droped the value in stack and that value is used as loop counter, why did the address of a get used?
You sent
so what is the right way to write it
You sent
i tried :A 2 1 > a@.(x);
You sent
got 00004 x
You sent
when i press ctrl-J i cant edit the line other than back space
You sent
also if i hav more than one command it only edits the last one, eg :A...; and :B,,,,; . it edits B not a choice
You sent
i fixed it
You sent
:A 2 1 > a@"(z);
John
John Hardy
The only way to edit is backspace
You sent
this works now
You sent
MINT V1.1                                > :A a@(z);
2 a!                                   > A                                      zz                                                                              
John
John Hardy
Yes!
You sent
i thought it would loop mem address times
John
a@.
Will print 2
John
So it's like 

2(z)
John
John Hardy
a. 
Will print an memory address
You sent
You unsent a message
John
a@ pushes 2 on the stack
John
John Hardy
a pushes the address of a on the stack
You sent
ah ok
You sent
i see
John
John Hardy
The edit stuff should ask you which definition you want to edit
You sent
nope
John
John Hardy
Do you get a ? Prompt?
You sent
ah nope, just tried again, i put in A and B, ctrl-L can see both, ctrlJ it brings up B right away
John
Ctrl E
John
Ctrl J just brings back the last one
John
John Hardy
Control keys
Symbol	Description
^B	toggle base decimal/hexadecimal
^E	edit a definition
^H	backspace
^J	re-edit
^L	list definitions
^P	print stack
You sent
oh yes it works now, it did hang so thight was issue
John
John Hardy
Use control E (^E is just notation, confusing)
You sent
thought
John
John Hardy
Maybe not hanging, you didn't know it was asking you for input
You sent
i press ctrlE then get ? then i add A enter and brings it up, great!!
John
John Hardy
Yes you need that 😅
You sent
maybe me lol
John
John Hardy
Sorry it's not fresh in my mind at the moment, even I have to look things up
You sent
sorry
John
No problem this stuff is exactly the kind of stuff that new users have to go through.
John
John Hardy
So it's good to hear
You sent
it proves am trying
You sent
lol
You sent
green thumbs
John
No seriously it does
John
I feel that the language has a lot of challenges that could be fixed with better syntax
John
Things like a should just return its value, you don't need it's address most of the time
John
Stack manipulation could also be simplified
John
John Hardy
But these are just high level thoughts at this stage
You sent
i see. i pondered this about reteiving the stack, 2 3, recall 3 2, soo if i do a / it treats it in reverse to call off stack
You sent
2 3 / is litery 2/3, back to front of stack 3 2
John
John Hardy
Yes it can be a bit confusing. That's why variables are usually easier to use. Try to keep the number of items you use on the stack to a maximum of 2 or 3. Use variables to store temporary ones
You sent
ok
Tue 10:35 PM
You sent
in this file
You sent
https://github.com/orgMINT/MINT-cookbook/tree/main/02-6-digit-light-chaser

GitHub - orgMINT/MINT-cookbook
You sent
i dont understyand this
You sent
#40| ensure that bit 6 of the selector byte is high
John
John Hardy
40 hex keeps bit 6 high. Bit 6 is used by Craig's bit bang interface so that's just to stop noise going out on the serial line
You sent
so it logical OR 20 and 40 to lock bit 6
You sent
#20 #40|,                                                                     

0060                                                                            
John
John Hardy
Any value ORed with #40 will set bit 6 high
You sent
oh yeah, its the only bit thanks
You sent
wow thats convient thru the number range. i was used to masking with AND and now OR as in | has a whole new meaning. nice trick
You sent
1 2 4 8 10 20 40 80 100 200 ....
John
John Hardy
Yes OR is kind of the opposite process to AND masking. it sets things to 1 as opposed to resetting things to 0
You sent
You sent
this was weird
You sent
:A B |;                                                                       

                                                                                
:B a@B@;                                                                      

                                                                                
:C ??;                                                                        

                                                                                
A                                                                             

MINT V1.1                                                                       
                                                                                
?                                                                             
?                                                                             
?                                                                             
You sent
was tying to take input to feed a b but didnt type it right then executed C and it reset
You sent
am i using ? correct
You sent
.....                                                                         

00012 00013 00049 00000 00000                                                   
?12                                                                           

                                                                                
=> 00013 00012                                                                

                                                                                
?                                                                             

                                                                                
22                                                                            

                                                                                
=> 00013 00012 00050 00022                                                    

                                                                                
? 22                                                                          

                                                                                
=> 00013 00012 00050 00022 00013 00022                                        

                                                                                
You sent
whats the extra numbers on the stack
John
John Hardy
No idea what you are doing
You sent
just reading input with ?
You sent
the ctr-L
You sent
in the stack is extra number
John
John Hardy
? 12

Will take input and then push 12

If you hit enter then you'll get

13 12 

On the stack because carriage return is 13 in ASCII
You sent
oh
You sent
what the proper intended use of ?
You sent
i want the prog to ask for input
John
To get a key press and put it on the stack
John
John Hardy
Yes
You sent
: A ? a! a@ .;
You sent
i tried it and it terminated at one input
You sent
:A ? a! a@ .;                                                                 

                                                                                
A                                                                             

00050                                                                           
John
John Hardy
Yes it just collects a single key press
You sent
oh i thoought it reads input
You sent
is just go or no go
You sent
on or off
You sent
binary
John
John Hardy
No just a key. You need to write a routine to read a string
You sent
my head hurts😭
You sent
:A ? .;
You sent
it displases ascii code for the key ?
You sent
displays
John
John Hardy
Yes
You sent
i type A the 1 get 49
You sent
i have to check asci table, but u know it of by heart lol
John
So you know 49 is the ASCII for 1
John
If you had used , instead of . You would see it in hex
John
1 is #31
John
John Hardy
2 is #32
John
John Hardy
I suppose a more intelligent ? Could have read a string into the buffer and returned a pointer to the start of it and a length
You sent
how to increment a auto and display them all
You sent
oh
You sent
a discovery ?
John
It would be a different routine but maybe more use than the current one
John
Just because this write that routine in Mint is a bit of work
John
John Hardy
To write that routine*
You sent
and to write it in mint itself is better
You sent
dont need more primitives
John
John Hardy
Agreed. Its a challenge though
John
John Hardy
The easiest way I can think of is to store a pointer to the buffer and loop around getting each character and writing it to the pointer. Incrementing the pointer and looping again. It should stop when it sees a delimiter like carriage return but it might be able to detect any specific character (like space)
You sent
noob asnwer.. yes sir
You sent
if its in the exam i fail
John
This might be an argument for having a nicer primitive 🙂
John
John Hardy
Mint is still a tricky language. A bit easier than machine code but still harder than a higher level language
You sent
:A \c ? increment \c  (\~ );
You sent
\h in there somewhere
You sent
so its a hard one, its not me
John
Hmm \c might be useful
John
John Hardy
I think it might only point to the start of the buffer. Can't remember
You sent
thats ok can chew this another day
You sent
i am working thru the spreadsheet trying to understad it bit by bit
John
Yep
John
John Hardy
That's great
You sent
iloveprogramming!! shud have made it a careers, got badly sidetracked
You sent
oh well at least i can get good at mint and asm
John
Nothing stopping you now. But I hope you also use high level languages. These low level ones are heavy going
John
John Hardy
JavaScript and Python are good to learn
You sent
python have tried
You sent
not much progreess
You sent
how to increment say a or b
You sent
in mint
John
John Hardy
a@ 1+ a!
You sent
oh thats simple
You sent
and inc a loop?
You sent
put this in front of ( )
You sent
:A a@1+a!;  A(,,,,,,)
John
How many times are you looping?
John
Because that's what you put at the start of the ()
John
If you don't know then you need an infinite loop which breaks
John
And you put the increment code inside the loop
John
John Hardy
0 a! 1000(A)
You sent
then as inc u test it to break
John
Yes
John
John Hardy
Using \~
You sent
ok ill try, btw i just tried 90000() vs 300(300()) and the second ones slower
John
John Hardy
Yes a bit I guess. How much slower
You sent
2 1 > \~
You sent
twice as slow
You sent
nesting is bad ?
John
Right that figures
John
Yes because each loop has overhead
John
The first example is running as fast as possible. Nothing to do
John
The second loop repeats the overhead of the loop 300 times
John
John Hardy
Every extra instruction in an interpreter is overhead. This is noticeable in loops
You sent
i see, flattenign things out is better
You sent
unrolling
John
John Hardy
Yes but speed isn't everything. Solve the problem the simplest way first then look at how to speed it up.
You sent
i did 300(300(300())) vs 27000000() the second one is fast
You sent
27000000000()
John
Yes
John
John Hardy
Empty loops are fast!
You sent
nice
You sent
bed calls
You sent
thanks john
John
Yes
John
John Hardy
Good night
Wed 11:55 AM
You sent
HI when u press the hex pad on the tec1d, the 74c923 chip sends a NMI, can mint be coded to catch this like the MINT "?" command and put it on the stack, my tec-scope may need this to choose different features of software, or is this redundant ?
Wed 1:03 PM
John
It would be possible. Right now $66 is doesn't do anything but it could be used to put the key in a memory location. Mint could then monitor this location to create what you are asking for
John
John Hardy
Craig has mainly decided what goes into the ROM below $100
Wed 1:19 PM
You sent
thanks
10:50 AM
You sent
HI John, Craig help me prog a ROM all good , but the tec1-group is only holding ver1.0. and CJ said he was not even aware you are upto 1.1 with fixes. when u have time cud u upload 1.1 with fixes to the tec1group. m
You sent
the other thing i noticed there is code for simulator and code for tec1 meaning one runs in asm80 and not on the tec. a little note on ho to setit up wud bbe be nice or its prob noted nomewhere
John
The TEC-1 group is certainly out of date. Better to use orgMINT
John
I think MINT should be removed from the TEC1group
John
John Hardy
No point having multiple versions
You sent
true. how is the config file and setttings to make it run from rom rather than asm80. is it intuative
You sent
just leave a link in tecgroup pointing to orgMint incase
John
Mint doesn't currently run on the simulator. I haven't thought about getting the bit banging to work on that
John
I mean the wicked TEC-1  emulator. Not sure if that's what you mean.
John
John Hardy
I invited you as a contributer to org MINT
You sent
oh thankyou am sure to kill something lol. not wicked thr sim of asm80
You sent
maybe just leave out the asm80 machine config file and add in bit bang
You sent
uncoment bitbang
You sent
ill try
John
John Hardy
You can't damage a version control system. That's the point of version control 🙂
You sent
😅
John
John Hardy
I can't run the bitbang stuff in ASM80, it just doesn't have the configuration.
You sent
John
John Hardy
It doesn't emulate enough of the hardware
You sent
so i cut and past it in and comment out the rest
John
John Hardy
But it works on real hardware as demonstrated by Craig. He only uses the terminal. I only use asm80 with 6850 emulation
You sent
i see,
John
John Hardy
Also Ken Boak makes it work on a rc2014. Not completely sure what he does, the only thing Mint needs is an implementation of getchar and putchar subroutines implemented on any Z80 computer
You sent
Write to John Hardy
```



