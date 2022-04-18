- Jan 2, 2021, JH and SJ. Hey Stephen, I've been talking a bit with Sandor, the one who wrote C code that code you were trying to understand a few months ago. I agree we need to bring it to the z80. It's much simpler than forth to implement. Thanks for agreeing, I went for it like a candy eyed child, compact, fast, sweet and most of all esoteric. For its code size, an experienced programmer could z80 it, in short time. Sandor is also Hungarian like me, though he is from the old world and I from born in Sydney, none the less we connected as friends. I found it hard to keep up with his knowledge in chats, but his humour and skill is up there. Yes Sandor is good value. He kept sending me cryptic bits of code until I decided to start paying attention. It's a nice little language it's just interpreted not compiled, so it's not really a forth but it shares a lot in common with it. Our actually works be hard to compile it so it could be made as fast as forth or faster with a bit of work. I think it might be a good candidate for programming the TEC-1 (although the serial io problem remains to be solved). That sample C code he sent is ridiculously compressed and stripped of any helpful variable names but the execution model it uses is incredibly simple because it only works with characters (with a few exceptions), this means that everything, commands, variables, user defined functions are just one character so they can be looked up in a table with 127 slots. This makes the reading from the input and the looking up of the routine to execute very simple. You devise your own functions with {X .... }  And all that does is put the address of the body into the table so that when it sees X, its just looks up that address. Because it's interpreted, it executes the source code, not any compiled code. Anyway I wouldn't bother trying to understand the code he gave you, you need an expanded and commented version. 
- Brian linked to a stable sure with by someone else, he refactored the code so you might want to look at that.  Meanwhile I have written a version of it in JavaScript called ts-stable which is on my GitHub. https://github.com/jhlagado/ts-stable . You can see a working version of it running here https://jhlagado.github.io/ts-stable/ I'll be working on some things related to this. I think a Z80 version once I've finished playing with JavaScript and C versions. jhlagado/ts-stable in github.com
- Hi John, i want to run your forth only in ram from 800-3000, 6 stacked 2k ram chips. what is the correct config for constants.z80 file ? so it all fits in there? thanks I have a series of constants declared in a file. I guess it could be moved up into ram but there's still the serial communicated. Right now that's expecting a routine at `38h because of interrupt mode 1`. Forth is written to start at 0 because that's where reset puts the PC, but if you can jump to 800 then the code could be moved there. I can test all this but what about the interrupt vector problem? There are ways around this, then but interrupt mode 2 is fairly complicated. thanks, Ill have to study up on int modes. btw whats the way to find each code block for each forth word? was hoping to use them as subs in asm code am writing.
- Each forth word has a label with its name on it. So the name usually follows the ascii chars in the word. For example; add word is called PLUS, the multiply is STAR etc. it's easier to call machine code from Forth than the other way round. I can explain the way the forth engine works but that would probably be easier over a Zoom chat sometime. Basically you have two pointers HL and DE which point at the current and next instruction. You need to set it up right before you call a Forth word and getting back again. Also Forth has special uses for the BC and the IX registers. So my advice is for you to write your to level routines in Forth and only call into machine code routines when needed to speed them up. Let me know if you need more help on Forth. 
- When I implemented Firth I was still pretty much a beginner in the language. I'm currently working on an updated and I think better version of Forth to run on the Z80. The goal with a little help on the hardware side from Craig Jones is a practical Forth development system. i looked at ur zedforth, compiles to 4.5k, wow almost fits. it's coming along. I'm not sure what the size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. this will be a more complete Forth than Firth. although I may mix more of the code between the two projects to get the right mix. you should be able to read the zedforth more easily, this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor, it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them). I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable. my plan is for a series of posts on how zedforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 but not until I've got it running on real hardware. Nothing abstract or simulated.
- yes forth chat is needed in the tec1 group. when combined with a little hardware were off. maybe if we also had a 4-command forth. ie (read, write, run, asm) that concatenates between :....; i can throw projects into the group. yeah a Forth style assembler is really needed. they exist, normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. I need to think about that a bit more. awesome. Im all for this creative retro. analysis, splitting the z80 atom. all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. but ur right. its amazing how fancy the assembler syntax gets and its parallel forth universe buddy. the 3 dimensional asm universe plus the firth macro dimension and worm hole concatenation. the four-command forth would be stripped firth and add asm inline? its like subtractive programming? also, i found out the other day the out() can output three bytes simultaneously on data and addresses lines. yes that's one of those z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. One of the tedious things about assembly for the z80 is that it has over 700 instruction that really dont do all that much.  you could imagine a series of Forth compile time words that worked more like this, or something. I need to think about this a bit more.

```
( add two numbers n n -- n )
: + C! add ;
```

- Jul 29 HI. I appreciate your devotion and quality of all your public communication. I struggle with that. Btw i saw your zedforth, wow its tiny. is it finished? ur reddit post was interesting with balancing out register use statistically. Sydney lock down keeps me in front of the pc too much. Found a wiki on dynamic programming; seems so much like forth again. Efficient use of small powerful algorithm with efficient register use seem key to all this fun.
- Hi Stephen, ZedForth is tiny because it's mostly empty! It's under active development at the moment but it's really unfinished so don't infer too much from it just yet. I am writing this the "right way" this time but using Test Driven Development (TDD) strategies as much as possible.  It would be worth checking in every few days to see the progress if you're interested. Start by looking at TEST.Z80 and I'll be adding to it piece by piece. For a more complete Forth take a look at stc-forth, which I think you will find more understandable than Firth. It doesn't use weird macros and s.t.c. stands for subroutine threaded code which is a little less mystical than direct threaded Forths like camel forth. It's really just a bunch of subroutine calls. After getting a fair way down the track I started thinking that these Forths I was building were not performant enough so I started to look closer at my design decisions and started comparing and measuring different execution strategies. I have now decided that trying to design the fastest Forth available for the z80 is a worthy goal. Forth is basically a compiler so I'm wanting it to generate a better quality of machine code that runs fast. I really hadn't been concentrating enough on this performance aspect until now. I'll be presenting something at this month's Forth 2020 meeting. I'll send you the video of its any good. This is all part of a project that I'm doing with Craig Jones, although he is probably running out of patience with me. ZedForth is my third attempt. I hope to get out of this cycle of writing and rewriting Forth! Eventually we will have a decent Forth so that people can stop running BASIC 🤮.

- August 9. hi. is it time to test drive Zed yet? Good question! 🙂 Still a week or two away. I've got most of the parts in place but right now it can only run tests, not the command line. But it will be faster. You can see I've started a series of posts on the assembly language that is backing it. I'm preparing a talk for this week's forth 2020 zoom. I would have liked to have finished it of course. It just takes a while in assembler. cool. good things take time. i goofed up my 8.8.8 driver board, it so cool there is all this comp science going on.  What are you up to with that? Yeah it's really happening.  I'm trying to just get more done in the programming side because I'm not really that deep into the hardware. Still needing to get a working Forth for the Southern Cross. the 8.8.8 driver 512 leds control as a cube. 
- I can imagine Chuck M is not at all interested in 8 bit systems. He's not even interested in standard Forth but his more recent dialect. Forth is really most comfortable on 16 bit and up (he designed it on a 16? bit minicomputer originally). Never the less it's great that he replied to you. zoom for forth group; There will be two hours of presentations (I'm not sure what will happen this time is because of Chuck [as a guest]) after that it's informal chatter but I know it will be very late by then (1am). 8 bit is still good and let's face everything else builds on this foundation. I'm still working on my Zedforth version. It's progressing well but I've been given a big job at work which had consumed all my free time. Hopefully I'll have more time in a week or two. I will continue documenting, something I started with Firth but you will have a better Forth to learn from with ZedForth. It should end up a lot faster too. was looking at https://github.com/jhlagado/zedforth there is no main.z80 file. Yes it's not finished yet. The only way to run it is to run the tests. I'll create main once everything is in place. Still missing a lot of the interpreter. This is Test Driven Development. Write a test for a piece of functionality which fails (because it doesn't exists yet) and then write as much of it as needed to make it pass. Then write another test... repeat. It builds up code, that this better tested, and needs less debugging to get it working. I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). You can understand the tests. They are in files ending with .test.z80
```
_test
.... Some code you want to test here
_end
.... Some code that pushes values on the stack
_expect "error message if test fails"
```
- The test runs and leaves some items on the stack. Calculates a checksum. The next bit pushes the values that the code is expected to leave on the stack. Calculates a checksum. If the two checksums don't match then abort and print the message. Otherwise run the next test. The checksums are a number that represents the values pushed on the stack and the number of items pushed. Feel free to ask any questions you might have. The documentation is out of date. The main thing is that the z80 stack is used for data (not addresses). The return stack is pointed to by BC' (the alternative BC). I use BC' DE' and HL' heavily for execution. Meanwhile I use HL for the top of the data stack (saves unnecessary pushes and pops). IX, BC and DE are spare. I use IY as a fast way to jump.
- Zoom; I'm not sure how long you lasted. It was a bit of a train wreck for the first two hours unfortunately but we did manage to get it into a proper q&a session eventually. I was a bit annoyed at the beginning tbh. there will be a video uploaded in a few days. October 10 https://youtu.be/zMfdef-nYGY 
  .  GA144 Powered by Lemonade-Bleach Battery. This is Chuck Moore's last Forth chip, the GA144. It's so low powered you can run it from a battery made with lemon juice and bleach.
- 5 Dec 2021 Hi Stephen! Mint is going to rock the TEC-1. or at least I hope you'll like it. It's very close to complete and should run on a classic TEC-1 even without a 6850 ACIA. HI, wow that's good news, u rock it!! you guys work so quietly, i feel like no ones doing anything, but it's not true. High compliments to you and the teams doing all this. Will be splendid to read the details and i am behind any effort to spread the news.
- Yeah we've been pretty quiet. I know Ken would have liked to post something but I told him to 1not make any announcements until we have video proof of it running on the TEC. Hopefully we can get people interested enough to try it. It's kind of a TEC-1 exclusive right now 😂 but obviously it can be made to work anywhere. It fits in just 2K and you can imagine how much squeezing I had to do to get it to fit! I think it's going to pretty fast and will run with Bit-banged io. Craig is working on that part of course. and Ken Boak. We are working on the documentation. 
- https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md 
- Ken B did a great first draft but we are now working on better examples. I think this current document just shows you the basics of stack manipulation and arithmetic but now I've got Ken working on practical projects and the result is getting better. GitHub - monsonite/MINT-Documentation . My contention has always been you need to use the language in order to understand it. Yes otherwise you're just narrating a language specification. The Mint language as you know started out as Ken's little language, but I've basically taken over the entire project and turned it into a very cut down Forth. I used my experience implementing Sandor's STABLE language to fix the original MINT but all the really good ideas come from my experience in writing Forth systems. 
The result is pretty impressive. It even comes with a few things that Forth doesn't have out of the box like arrays. It's a batteries included language. 
- cool, have u been inspired by APL style ? I confess I still need to study APL but I have been inspired by other array processing languages so it's easy to write, reduce, map and filter routines. You can see how to reduce an array here https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md 
Yeah I feel APL has a passionate following like other unappreciated but powerful languages. I need to spend some time with it eventually. i have a copy of the apl 8080 source code, off then net. Hmm ok I can read 8080 or at least I used to be able to! It's my first microprocessor. i want to bridge the analog computing gap as well, B Ulmann does great things. this is exciting; have to match the projects to the new MINT and explore the project universe. You know Bernd wrote his own APL style forth language. I feel this is the right combination you've been looking for. To be honest i think it's better than Forth at least as a the starting point. I still need to make it more powerful to handle bigger projects. At this stage with the 2K limit I had to leave out some features. I'm working with Craig to then design it to work with 8K. Then I think it will be very capable. Even now there are parts of it that are written in Mint itself. The text line editor and the backspace handler is written in Mint 😅 so right now mint can do prog, drive and read ports etc. You can do anything that machine code can do including accessing all the TEC-1 hardware right now, u could burn a rom drop it in and bang to port. That might make exploration of hardware easier, even if you end up rewriting it in machine code after prototyping in mint. To output a byte to port one you go: 

```
> #FF 1 \O
> #FF 
```
- is just hex notation. It could have been 
```
> 255 1 \O
```
- bit bang port talks to the terminal, Craig has all the details. It seems pretty straightforward code though. Less than 200 bytes for bit banging. Even less for 6850. It requires a 4mhz crystal to be accurate. And it talks at 4800 baud. You can go faster with the chip /4800 baud as long as u got the right baud crystal i think its just a divisor. It's basically whatever Craig did on the original Southern Cross. It doesn't use interrupts so it's more limited but it's amazing that it works as well as it does. With an interrupt driven acia you can paste text into your terminal program and the TEC can receive it as fast as you can send it. With bit bang you paste with a delay in each character but it actually works just fine apart from that. So you can edit your program on your laptop and use cut and paste to get code sent to Mint. the delay is a terminal feature. use Tera Term - Terminal Emulator for Windows https://ttssh2.osdn.jp/index.html.en
- Yes I wanted you to know first what's planned. I think we will have a ROM ready shortly so the plan is to announce in December. Sooner the better but Craig wants to get some issues fixed on his 6850 board. Yeah I want it to work. It has automated tests so I'm pretty confident it will work. It means I can refactor code without fear of breaking things without knowing it. It already runs in asm80 of course. You could try it out there https://github.com/monsonite/MINT
- You just import the repo into asm80 and emulate the file TEC-1ROM10.z80 . Apparently the word "refactor code" was not used before the forth community coined the term in the 1980s. It's very mathematical of course but programming with a stack is very similar to doing algebra. It's a common term in software engineering.
```
> 1 2 + .
> 00003
```
- I would have preferred to drop the leading zeros. This is Ken's code. One day I'll fix it so it just shows 3 😉. No dictionary so it's just all the symbols plus many alt combinations. To count to 100 `10(.)` They at least start aligned like hex numbers do. With nearly nothing spare any improvements will have to wait. The README has the whole language in a table. You declare a definition but can only use 26 upper case letters. `:A `hello World`;` .
Yes think of it like a zx81 basic but in 2k instead of 8k, And faster I think. More like a Jupiter Ace but 2k, Did I mention it was 2k 😅, I think you will have an easier time reading and understand this code, It's way simpler to read (and frankly develop and debug) than Firth 😍😍 If you define a few definitions you can list them by pressing crtl-L. You can edit an old definition with ctrl-E, It will ask you which letter to edit, You can use all the lower case letters as variables. Many commands are accessed by a `\` . You can see the state of the stack with `ctrl-P` . Honestly Stephen I think any feedback you can give would be a big help. I try to keep the README up to date. The documentation might lag a bit but it's pretty good. Just allow some time to get it. The great thing is that you have these variables a..z to use so you don't need to do as much stack juggling as Forth. A secret (less documented) is that you actually have \a..\z to use as well so that's 52 variables. I used a symbol to mark a character following `:A .... ;` or `
:<char>.....;` . You can run the definition by using `\G`. `?A\G` would do the same thing as simply `A` . Yeah I think the wording needs correction. I use the word opcode but there are user defined definitions and built in operations. They are both a single character. i trigger on opcode as z80 stuff, but its mint code, I'll probably call them operations, But getting the language right is certainly an issue. No I appreciate it. This is exactly the time to all questions. Better now than once you've learned and memorised ask the WTFs 😂 Because everyone at this stage is a noob. There's a lot that will be familiar but the syntax is new. also `"`, means duplicate the top of the stack. Why? Because there are two ticks side by side. In forth that's DUP. like this `'`, means drop the top of the stack. Why because it's a single tick by itself. That's DROP in forth. Yeah most are ok once you've learned them. They make sense like `& | ^ ~ \\` for AND OR XOR INVERT. There is a weird one that I will blame Ken for 😂 the `{` it means shift left and `}` means shift right. You get used to it. Most things are learned quickly. `(....)` is a loop. You put a number at the start. But a loop that goes only once it's like an IF THEN. So if the number is 0 that's considered false and the (...) Won't run. If it's 1 it's considered true and runs once. Read the documentation I linked to earlier https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md The README is a very brief summary the documentation is like 9 chapters so far. This is like a tutorial. I think it's good, Ken did all the work. I just think it only scratches the surface of what you can do with Mint, so we are working on much deeper examples than the see here. bug free ? I think so, but it's not very tolerant of user errors right now so it can crash. For example you can crash it with a `;` if there's not a matching `:` . Catching errors takes space so not needed if u know what your doing. But I don't think there are actual bugs. That's what my tests are for.  
- maybe write a program in mint to check your mint program. I would like to make things nicer. Crashes are not good. lets call it "Mint Lint" I think I will have space after I optimise the code. But I'm resisting the urge to rewrite it from scratch right now. Too many Forth rewrites...I need to release version 1.0 before looking at that. True id like to write most utilities in Mint. You will see a file there test.z80 it has a lot of tests. You can learn Mint by looking at it BUT unfortunately the assembler forces me to write `\ as \\` .  so you need to remove the second `\` before typing the code onto the MINT command line. So you can do an array of 16 bit values by simply typing `[ 1 2 3 ]` , Mint will allocate the array and return a pointer to it on the stack and the length. You can declare a byte array by doing `\[ 1 2 3 ]` and it returns the address and length in bytes. That's pretty powerful for a simple language. I want to do strings as well but ran out of room. Next version. But you can print strings of text by typing hello, That's the back-tick 
```
`  not '
```
So anyway that's a lot to take in right now. Do feel free to ask me any questions, I'd appreciate any time you put into it. 

- SJ and CJ, mint nice work! My job is getting it to run on the TEC/SC so I have to learn how to program it myself, I'm not a Forth guy either so it's going to be a steep learning curve! I think Ken and John have squeezed a lot into the 2k space of the original TEC ROM. Yes, It only runs through a serial port, The whole idea is to get it to run on an old TEC-1, 2k rom 2k ram. Of course you need to add a serial port to the original TEC, it will support either bit bang like the SC or 6850 ACIA. your APU board would be perfect! the maths chip as well so mint can do higher maths, it's all part of the fun!😂😉 we will have to do a mod on the TEC board to gain some IO, I will talk to CH and get his thoughts. I am about a day away from trying the APU, so don't get too excited about another rev until we get it fully working!
-11dec2021 SJ and JH 
```
56000 44 / .
00032
.
01272
```
- hi, my ques is what is the 32 ? I'm not sure if it's documented well but it's the remainder, 56000 modulo 44. Sorry I meant to type more and got distracted. So the `/` is really `/ mod` and it returns two values. If you just want the whole number division you drop the modulus part. `56000 44 /` If you want just the modulus you swap the results and drop the division part `56000 44 / $`  This means that every division is basically a fraction `56000 / 44 = 1272 32/44`   No floating point arithmetic but no loss of accuracy either, apart from 16 bit accuracy.
- 16 dec 2001 sj and jh. HI. sorry to disturb in the day time, quick ques, is it time to burn a rom from git/mint and try in tec1-d? Hi Stephen, it's a little early because Chris is still working on the low level routines and hasn't merged them back to the main repo yet. I think the place to look right now is https://github.com/crsjones/MINT where there is working code for the TEC-1F. You'll need a bit banged serial connected to the TEC-1D, you can probably then run Chris's serial monitor. Once that is going Mint should drop in just fine. We will be making a release shortly with everything in one place. Hi Stephen, we have put a fork of Mint and the Mint documentation into the tec1group. This will be the place where all the tec1 specifics will be made available in the next few days 
- https://github.com/tec1group/MINT 
- https://github.com/tec1group/MINT-Documentation. 
- You can see an example of creating a counter on the tec1 displays here 
- https://github.com/tec1group/MINT-Documentation/blob/main/counter.md
- excellent, well done!!! am in your debt. It's shaping up to be pretty good. I'm pretty happy with it. We measured some rough speeds, Mint is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see, so for a 4 mhz clock is that like 400 kHz clock, we need to come up with more representative programs in native and mint to get a fair comparison, right now we are just doing raw loops with noting in them. On a 4Mhz Z80 run Mint, it would be a 10th less of the speed of native, that's a guess, so that means it would act like a native z80 running at 400 KHz. Given that the original tec-1 ran at like 100Khz and Mon-1 expects that to do the music, I think we have enough speed. 😉 I was worried about this for a while but it seems pretty good. I need to give it more realistic benchmarks though, ones with calculations before I make too many claims. Yeah take a look at this example because it uses a number of Mint concepts, you can use the documentation 
- https://github.com/tec1group/MINT-documentation/blob/main/counter.md for more explanations or just ask me. 
Documentation: https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md 
- I really don't know why BASIC was the only option back in the 1980s, There was one Forth based Sinclair clone but not much else. These days its all MicroPython but thats slow too on small machines, maybe the change was so radical, forth can look off world to the lazy eye. it's a good ques. maybe the syntax put people off. i think its super good or the lack of higher level maths. Yeah it's probably fell between the stools, neither machine code nor high level language. The target for Mint is for machine code programmers who want to prototype quickly. The interactivity and no assembler or compiler is the main selling point. But you still need to understand bits, bytes, memory and ports. its perfect 😍 i want to write a sine function, or log or roots. I think you'll find it useful. Ok let me assist you because there's probably a lot to learn for both of us. The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. Also I though Mint is easier to use than Forth. Anything you learn in Mint can be applied to Forth however the best thing is there are lots of global variables available so you can get away with less stack juggling. i thought of that so many variables and forth is just a stack. perhaps a first step is take all the regular forth words and line up to mint, then write mint code to bridge all the gaps them build up from there; to evolve a library. Yes. I mean you can create variables in Forth but I find variables easier especially while learning and still trying things out. The system is still limited though, keep in mind it's a 2K language, but we can explore how to work with those limitations and to expand and improve them. Tiny basic, the smallest basic is still 4k add more ram and u cab write more code. it uses a heap, you don't always have the use the variables. You can create arrays of any length in memory. Yeah a big part of introducing Mint to the TEC-1 group should be the explain how the ROM works
- Trampoline; That's a definite speed feature I learned from Australian forther Peter Jackaki. It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double. But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page (hence the"trampoline" which is Ken's term he learned from the Gigatron guys), So you put you primitives in that first page and jump out for the longer routines. A byte gives you one in 256 bytes to jump to. You can put a routine right there or a jump. Short really common routines are inlined in the 256 bytes but you can't fit everything in there. So all the classics are there like dup, drop, swap etc.
- the classic toggle a led, what would the mint code look like ? If it's on say port 2, bit 1

```
1 2\O 0 2\O  \\in ver 1.0
```
- `2\I` reads the port and puts the result in the stack. `\I and \O` are examples of `\` commands, that's how I expanded the vocabulary from tiny languages like STABLE and made it more capable like Forth. cool.. so we can make code example retrospectively to all past code examples issues TE10-16. i think revisiting all past ASM code projects should be converted to mint, that will prov how good it is and take code examples from basic and convert to mint, or from FORTRAN, or from Python, there is a text book on scientific forth, that's worth conversion to mint as well. Yes exactly. I think they would make good examples. A flashing LED might needs a delay so maybe `1000()` . 
- There are some advanced examples. I implemented map, reduce and filter over arrays. I still don't understand arrays, I know in math but not sure in code. I'll demonstrate. There is a lot of power in arrays. Don't worry about understanding this yet. Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md .It shows how you can do a bunch of different actions with little code. I hope you find this useful. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. So Mint is not meant to be advanced. Hopefully we can improve it to make it more useful. I think Craig is enjoying playing with it with his hardware, so I think it may work out good for a few people who like to make things. I'm not expecting it to be a good success outside of say three or four people in the group. Anyway I'd say your interest in forth on the TEC-1 was a big part of the reason why Mint exists. really? yes i am manic for it. lol. what would it take to get our 300+ members to say wow, and get involved? have do find some outstanding project to put it in. Yes for sure. I had you in mind as my target  🎯 😉 audience. Yeah we have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it I think. It's a lot easier for people to make hardware than to write software. There are some exceptions like Brian but most are hardware first people. You can embed Mint in your machine code very easily too.

```
CALL enter
.cstr "Hello World"
JP (IY)
```
- You need Mint to be in memory but then you can have your own code in rom too, so call mint from asm, as well as call asm form mint, `zzzz prints zzzz` in Mint. Yes to call ASM from Mint. You could load some code in an array
```
\[ #c3 00 00 c9 ] \X
```
- That's just one way but `\X` executes machine code. I'll need to check but RET returns you to Mint, So you will find some Mint code inside the ROM. I handled a few things like printing the stack and driving the backspace key using Mint code to list the words or something Ctrl-L lists the words.  You use `?` To get the address of a definition.
```
:A 100 .;
```
- `?` A gets you the address of this definition
- `?A \G`  would run the Mint code at this address
- `\G` executes Mint code
- `\X` executes machine code
- There's a lot there and the documentation is still a bit basic. Check the README for a brief explanation of all the commands. But it's only 2K so you'll learn a lot just from reading the source. I like to try and talk about this stuff! I'll give you time to try stuff out. I don't want to overwhelm you with too much information. But please don't hesitate to ask me any time. I can always respond when I'm free to. I'm keen to hear what you think about it.
- 10-4  there will be a radio project for the tec1. Am cooking one. I haven't thought much about those stuff before the TEC-1! I used to have a CB radio. Ok that sounds interesting. You always have things on the go. Well definitely do it. We'll solve it in Mint. CJ is doing serious work, His really good for hardware. Yeah I think he's digging it 😄 I think Craig wants to do the 7 segments first because it's very TEC-1. "a video sent" I just thought you'd like to see it working. Hi Stephen. Just to let you know, we'll be doing the first Mint post this evening. The TEC-1 Mint ROM code is already up on the tec1group/MINT repo. I'm writing another tutorial in addition to this one, a bit more problem oriented. 
- Not coding in mint excludes you from tec-1 club, haha. That's a controversial statement! But we can do anything. Brian has shown the most interest apart from you. I'm going to put together more TEC-1 specific examples. Check out the Mint-cookbook repo. Only one example in it so far but it will grow over the coming days. Also check out the tutorial I'm writing there https://github.com/tec1group/MINT-cookbook/blob/main/mint-tutorial.md .It's slightly different from the text Ken wrote. hi Stephen I pushed a quick fix into the repo so you should have a more stable version now. The issue was just with `^P` (ie control-p). let me know if you see anything else that's not quite right. Just pull again from github into asm80 to get the latest. Under flowing the stack is going to cause issues with the print stack routine. I'll have to see what I can do. The problem with underflows is that the depth of the stack becomes negative. Print Stack is supposed to detect negative numbers but it's not working too well at the moment obviously. If you treat a negative number as a positive one accidentally it's going to be a really big positive number. eg `-1 is $FFFF`. 
- It's good. I will see what can be done to make it more robust. The latest is at https://github.com/monsonite/MINT the TEC 1 group is gets synchronised manually. I haven't done that yet so use the monsonite one for asm80 emulation. I've got a few things to look at tonight. I'll let you know when I've got something worth looking at. OK I think I finally fixed the if...then...else mechanism which was also breaking ctrl P. even if you underflow the stack it should still keep working (printing just => for a negative stack depth)
So pull from https://github.com/monsonite/MINT into asm80 and continue to experiment. As long as its the latest code, ctrl-P should work. Please let me know if you cant get it to work. Also keep trying to crash the command line. It is valuable info especially if you know the steps that led to the crash. This will help me improve the robustness. Unfortunately crashes ruin the interactive experience so I'm trying to reduce the most common cases. The piece of code I was trying to get working is `\()()` , this is the IF THEN ELSE mechanism of MINT. You put a condition of TRUE (1) or FALSE (0) in front of `\(` then you put the "then" clause and close with `)` then else clause then follows between `(` and `)`. For example:

```
2 3 < \(`true`)(`false`)
> true
```

- The problem I was having was that it wasn't nesting inside loops and I was using that to drive the code behind ctrl-P . Anyway it seems to be working now. Please keep the bug reports coming they are really helpful. also Facebook mangles MINT code but you can preserve code in messenger by starting with three ticks (lowercase tilde key) on a line by itself and ending with another set of three ticks on a line by itself. Ignore the brackets, as .md does not like 3 ticks as a tick example.

- MINT.asm line 1257 looks like this?

```
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)
```

- it's weird that it stopped working because i didn't intend that, emulate also compiles so changes will take. i found the problem. OK and you are running TEC-1ROM10.z80. i have a TSR for APL in background, now i killed it. it works now, fudge, so sorry, ah was the key being intercepted? yep. i play with APL with that weird keyboard, right! awesome. I've never done anything with APL, a project for another day. too much to learn , ur skill level does my head in. lol. i like APL, has that roots feel. yes I like the idea that its all arrays based. I feel there is something cool about that for small languages all the chars are weird but anyway so true. did crt-p went mad, started dumping endless 5 group numbers, lol, so is it working now. i hit reset to stop it. OK I need to prevent that, that's an underflow but it shouldn't print anything if the stack is like that. doing crt-p a few times is always ok, but if doing a row of ..... then crt-p again, bug, underflow?, negative stack position? yes. so me putting a long row of ....................... is digging into the negative range, so you pushed 5 numbers, printed stack, dot printed 7 numbers, print stack. The depth of the stack `\D` should have been negative and the test for - - - - negative numbers should have kicked in, try 

```
\D
1 2 3 \D
.
..... \D .
```

- Yeah so `\D` pushed the depth of the stack on  the stack, yeah but you did ....... first. I agree its the wrong answer. I was expecting a higher number so my test is failing, needs work. Indeed, I have a few ideas, the \D should be returning a bigger negative number. I'll look into it, not at all this has been a really interesting challenge, also the size constraint has been very tricky. im really pleased with what i managed to squeeze in. it's fairly decent. It's got arrays. i am stoked as well. its super excellent. but every modification usually involves shift routines around to fit, it's better than basic, agree. 
- Mark Jelic remains unconvinced about it. he think its harder than assembly but I actually think is hard because he already knows this hard thing which took him years to learn and finds the simpler thing harder because its unfamiliar. It's the difference between "easy" and "simple". Easy is the thing you already know. Simple is the thing with less complexity. new stuff is exciting and the possibilities, id never trade into simple unless its "irreducible complexity", simple can sometime be hard. I'm a big fan of simple, it's harder to reduce complexity than it is to increase it. Learning new concepts is harder but the end result can lead to greater simplicity. It's like mathematics where someone talks about the elegant simplicity of an unfamiliar concept. It takes work to get to simple. 250 old nerds; 50 year old teenagers 😉😆😆. its why I still have to choose my words carefully when I talk about TE, they are deeply conservative. frankly only a few are creative and they have taken to Mint, less than a handful have to crank out some project to draw it in, yeah we have to be like the magazine, lots of projects, lots of repetition; exactly! it will get there but it needs perseverance. I want to go bigger with mint than this group but it needs a lot of work no matter what My advice is to forget other languages and think about it like assembly for an imaginary 16 bit cpu. 
- Use lots of definitions and keep them short, like 30-40 chars long, each definition should only do one simple thing, it will be made up of groups of commands, use spaces to separate them when it makes sense. Use variables rather than a lot of stack juggling, you have a..z and \a..\z, don't pass too many arguments in a definition, just 1 or 2, maximum 3. This is not C.  so this is kind of like the advice that Chuck Moore gives. The beauty of MINT and Forth is that composition, in the mathematical / algebraic sense is easier than with other languages. You can make these short reusable pieces, test them thoroughly and then just join them together like legos. I think it's extremely powerful. no I think the errors are correct. the emulator will be in sync with the mint engine. it prints slowly though, so I/O is much slower than on real hardware. Mint without serial i/O is very fast, so great for hardware. I'll fix the errors. You've given me plenty to go on. btw anything you learn in Mint will help with Forth, although now I'm more interested in Mint than Forth 😉😉 I'll be presenting Mint to the Forth2020 group in February. with ken, u did the heavy lifting, yes, and Craig if he can stay up that late. It's tough. - It's been a great collaboration but they let me take over in the areas I wanted to take over. Craig's bit bang routines made it possible for the TEC-1. Eventually I hope to get USB working my original TEC-1, but I still have some work to do on that. Hardware is not my strong suit these days 😉

- 12/22/21, 11:53 pm I fixed that ctrl-P issue now I think. HI, ok ill try soon. whats the max stack depth and per line entry depth ? how many characters can i send before CR? to test i suppose don't test outside of capability then its not an error. if a send a long string of `.....` then maybe i am making an error. There's `~128` slots on the stack. If you overload it you'll overwrite ROM. Not an issue for real hardware but maybe one for asm80 emulation. No normal Mint program will use anything more than a two dozen slots. The input buffer is 256 characters long. I don't currently have a limit check on that so don't go too long, it might overwrite memory. I'll see what I can to fix that. i think you are popping more than you are pushing. I think I might be able to put in some protection against that when in interactive mode. I dont check while running the program if you have popped too many, a check like that would slow things down, but in interactive mode I might check for a negative stack pointer and set it back to zero, the tally of pop/push does it matter ? so long as stack is cleared. it's an interesting issue because people are going to do this. They don't know the state of the stack pointer. so how to manage the sp status ? its a literal stack pointer so if you pop a lot then it could go below its starting state. It could be fixed with more pushes but I think it needs to be fixed for command lines use. 
- `\D.`, `65532` is the correct answer above (-1). MINT doesn't automatically format numbers as signed so numbers about 32000 are actually negative numbers. I'll think more about this. when `\D` goes into negative territory, it's basically an error state for the command line. I think it should be reset to 0 in that case. When running a MINT program though I won't check it, just make sure they match.  Chuck Moore got around this in his later forths by making his stacks circular, so it didn't matter if pushes and pops were matched. But I don't think its too hard to match them in code. It's a sub-optimum solution 😉 "known behaviour". Like typing too long on a line, I think this is a bug from the interactive use perspective. So I'll fix it. i only did 3 ... not deep. it's potentially a pretty serious issue, anything that pops above the stack is not good

```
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
```

- was hoping crt-p would be rock solid as its a checking tool to see where ur at. `\D` is but you shouldn't have this issue. I'll reset the stack pointer to 0 if it goes negative while in interactive mode. The data stack grows down like the return stack. Pop too many data items and then push some and it starts to write into the RAM of the return stack (!) fortunately the return stack is pretty large so I don't think that's a big issue but you can see that interactive mode pushing and popping needs to be made more robust.
- 12/24/21, 3:04 pm OK I put in an extra check to deal with popping the stack on the command line. If the stack pointer goes below the start of the stack it resets it to the start. It won't stop everything you might manage to do within a single line of text but it will do a better job of keeping MINT on the rails. 
- HI, after doing `><` or `=` the original parameters are removed from the stack. why? is that normal ? 

```
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
```
- shouldn't the second answer be 0 10 ? Can you paste that again but put ``` on a line above and ``` on a line below? that way I can be certain I got the text right. is this the text?

```
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
```
- HI, after doing `><` or `=` the original parameters are removed from the stack. yes this is normal. every operation consumes its arguments. if you want to preserve the two values you should copy them, to copy one argument, you duplicate it with `"`. to copy two arguments is tricky but easy to do with `%%` `%` means OVER ( a b -- a b a ), `%%` means ( a b -- a b a b ). So use `%%` before `< >` or `=` if you want to keep the values for a later calculation. Always assume that a command will eat its arguments.

```
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               

5 10 /
=> 0 5
``` 

- this is correct ? how many times does 10 go into 5? 0. what is the remainder of the division 5/10? 5 (it's the numerator), if it goes in 0 then 10 is still left over ?  No. It's a modulus of 10. It's the top part of the fraction.

``` 
15 10 / 
=> 1 5
``` 

- 5/10 is 0 with 5 left over. 10/10 is 1 with 0 left over. so "left over" is not the implied meaning, its modulus used. confusing. Modulus is the remainder. Same thing. so its not even left over, it was used if the division was not able to run, then what keep 5. why keep... This is integer division, you end up with fractions. 5/10 gives you zero but you know there's more than zero. You can't express it as an integer but you can express it as a fraction. You know the denominator already (it's 10). The remainder or modulus is the numerator. The answer is X whole numbers Y modulus. `X Y/10`
In this case that's `O 5/10` . Obviously 5/10 can be rationalised further to 1/2. ok i see, have to think whole numbers. That's the complexity of not having floating point. But you get very good precision for rational numbers. 1/3 instead of 0.33333333333 etc. Irrational numbers like Pi have to be approximated by fractions, so we lose precision, no rational for pi, then 22/7 is not good enough? 355/113 is a reasonable approximation. With bigger numbers on numerator and denominator you can get a higher and higher degree of accuracy. Ultimately floating point is just a hack like this. Everything is an integer in computing, this is very interesting, have to rethink lazy notion of floating and get back to integers. leaving things as integers is a method i haven't got my head around yet. due to lack of programming, hehe. The Z80 doesn't have a co-processor, Unlike modern CPUs. Yeah. You can implement floats in Mint but it's more work. when i get around to doing git/tec-scope i will have to think a lot about fractions to figure out the coordinate system, Stellaris can output co-ords in serial io ascii code, i hope to feed that into a mint program, to control the motors, or read the rotary encoder and go back the other way. i have to see how Stellaris does it, maybe they are fraction codes. The alternative to ratios is fixed point arithmetic. The results need to be scaled. Floating point can also be done. Floating point is an integer part (mantissa) representing a number starting with 0.xxxxxxxx and an exponent part representing a power of 10 (or 2). It's the equivalent of scientific notation for large numbers. i see, sorry about dumb basic ques, shouldn't load you down with it. To add two floating point numbers you have to scale them so they both have the same exponent and then add the mantissas. ie to add 0.123x10^9 to 0.1111x10^10 you have to scale the first one to 0.0123x10^10 then add them.

```
0.0123x10^10 + 0.1111x10^10

=> 0.1234x10^10
```

- No its all good. It comes up in forth discussions as well. In Forth there is usually a third stack just to handle floating point numbers. 
- 2 feb 2022 Wed 11:45 AM hi John, when dealing with big numbers, when it exceeds the limit it rolls over to 0 again and again, is there a way to count the number of times it rolls over. with telescope code i need `60min x 60sec x 360deg = 1296000` seconds is a full revolution. if i can get the stepper motor to move a second (still too big) it would be a start. Are you talking z80 or Mint. In z80 you have the carry flag. mint sorry. I think you need to detect for zero after an increment. ok thanks. So yeah carry or overflow would be good to handle but there's no mechanism in Mint. Only something like,

```
a@ 1+ a! a@0=(b@ 1+ b!)
```
- Where b only gets incremented when a wraps around to zero. would a small code change to trip the flag be possible in mint? I'll have to think about it. It's an error condition caused by any numeric routine. But for a simple increment of one, just checking for zero should be enough. hi when u run `\X` how do u recover back to mint? i put in code and it goes into darkness. I will have to check but you should be able to RET to Mint. do i use op code RET? I'm not sure what version of Mint you are using, But yes RET. But I changed the syntax in the latest MINT. `\X` is deprecated, there's another way. `\A` to `\Z` are not used any more. Been like that for a few months ago I need to see what documentation i need to change. what is the central source? is it still orgMINT ? Yes, Get everything from orgMINT, That is the source now. So for example `\O` is now `\>`. I just think you need to make sure you are using the latest. It's been stable for a few months. I haven't changed it (need to get back to it again). Keep me informed of your progress and problems. I'll try to fix them if they are bugs or wrong documentation. Don't use anything from monsonite or TEC1 group. in ver 1.1 you have `\#0` execute machine code at address. i want to execute from array etc `[ff ff c9]`. You could do it. Make it a byte array ie `> \ [ ff ff c9 ]` . This returns an address and a length. Drop the length and execute `> \ [ FF FF c9 ] ' \#0`.
- Mar 9, 2022, 10:04 AM hi how do i read the value of registers? Hi Stephen. Mint is an interpreter so the registers are being used in various ways. So they will keep changing unless you are very careful. You can execute machine code though. You can push the value on to the stack but you need to do it with care. Have you tried to run some machine code in a byte array yet? You can push a register pair's value on to the stack and read it from Mint later. 
But I'll explain the details after you tell me what you are trying to do and what you've attempted so far. It might help if we do a video chat in the evening. I haven't been doing much coding lately but I'd be happy to help get you over some hurdles. If Mint needs some tweaking this would be a good opportunity to do it. Can be any evening. 
- Mar 13, 2022, 3:24 PM hi so many versions of mint. which is right version for 2k ROM tec1d with bitbang? The other day my question about registers was to to do with a program that was calculating square roots I wanted to call that program but not my muck up the internal registers of mint but I haven’t quite worked it out yet because the code is not mine it’s off the Internet and it’s still a learning process for me but I thought it was rather interesting I’m trying to go to the next step in and burn rom. Chris told me not to bother with burning but rather to get the EE version which I have ordered from the Internet and it will take some time with all the usual disruptions. I love the TE1 very much and all the work u guys have done. Best to ask Craig Jones but bitbang is turned on by changing the value of a constant in the constants file. I haven't got it in front of me at the moment but it's fairly straightforward. I would suggest you create a small routine which does very little. For example adding two 16 bit numbers and pushing the result in the stack. Then it will be a simple case of swapping the adding code for something more complex. Leave it with me and I'll create an example of this as a starter, then we can take your routine and set the registers as appropriate. I'll let you know when the example is complete. Really appreciate your perseverance Stephen. Let's work together to solve this issue. The reason why I need to be involved is that there are tricks with the stack involved which i just need to work out so your routine can work from MINT. 
- Mar 14, 2022, 9:17 PM hi silly little github ques. why do some folders import into asm80 and some dont. is it to do with path depth, or a permission thing? As far as I understand if ASM80 doesn't work with folders at all. It imports folders but turns them into files which is useless. so I think it's better to just import repos that don't have any folders in them. so it can only access root level at destination. i see. Yes. I don't use folders in MINT just keeping everything flat. the notes suggest got to mint-builds, pick the one u want then import, when u do this it fails, then a newbie out there has to convoluted a way to get all the files across, this should i suppose be more tidy. It would be nice if within asm80 can call a source? I think Craig Jones can help better in this area. I haven't run MINT on TEC-1 hardware yet. Only ASM80 using the 6850 emulation. Craig has run it using a TEC-1 with bit-banged serial. ah there is a local file beta system that seems fine in asm80. am waiting on a UV eraser for my roms and some EE roms, soon mine will boot mint 1.1. 
- have u stopped development on it for now? Yes for now. So it's stable. I did a ctrl-d today and it hangs. i meant to do ctrl-b for base. i should not send any illegal input? Ok I'm not sure. Anything else should have caused a NOP so I'm not sure what happened. The system should be robust against this sort of thing. So consider that a bug. Ctrl-d should do nothing. i am embarrassed to find bugs. i love mint. Finding bugs is useful testing. I'm embarrassed that I put the bugs in in the first place 😂. The tricky part is the 2K means that any code change requires code shuffling to make it fit. Its very very tight. Thats a miracle and super useful. It does a lot in other 2K. it does. Cramming for maths stuff like log, roots, sin etc is out if the ques and more string manipulation. more maths... Yeah I think about 2k would be needed to add real mathematical routines to Mint. You can do anything with more ROM. so true. but 2k is a landmark!! Tiny BASIC does less and requires 4K. mint is way better!! or forth. Yes. With more ROM I would use it to implement Forth. Mint is a bit simple and harder to read. But I think it would be possible to make a more friendly language which was still tiny. Sounds awesome. The camp is still split between 2k tec1 or modding it and the SC-tec1. Unfortunately it's still locked to the Talking Electronics stuff which was never intended to be so limited. I'm more interested in innovation and so is Craig. I couldn't care less if JMON does or does not work. Its a curse.
lol, it had its time. your right, innovation is needed and is coming slowly. 
- ques. `? \< 80` this would take input from a port, is `\<` enough? or is `80 \<`.  I think. and the `?` is input from keyboard only? I think so. I made this changes in 1.1, I'm a bit vague because I need to look. But yes `?` Gets input from keyboard `\<` reads from input port. these `\<` and `\>` are on and off the stack then. so xdata and xport as in `\>` outputs xdata to xport, xport `\<` reads from xport and places the data on the stack. Everything uses the stack. yep. there is a lot of explanation missing in the chapters. can i help with it? YES! 
- Ken Boak has lost interest in it particularly the newer stuff I added. He mainly wrote about the arithmetic stuff which is fairly straightforward. Anything starting with `\` is kind of "new" and not really covered by his documentation. That's why I started the cookbook but it's incomplete as well.
so i should find the gaps and make a list then ask, your answers then i write up. Sounds like a good plan. I can add you as a contributor to the orgMINT repos. You are in the best position at the moment because you are trying to piece it together and get it to make sense. I'm both too close and (lately) not close enough. 
- All of us are motivated by interest. I haven't done that much in MINT because interest in it has been low. i am very keen. ill stick with it. That's great. I think that a language like this is better than machine code and could go somewhere. I'm keener if you are. when i get over the learning curve i will pump out projects with it, and pull in small ASM fragments as well. Excellent. Yeah I would like to assist. It works make a much more polished product if we can fix the problems as they get found. ok this is my 2022 commitment. Yeah integrating fragments of z80 is a very valuable feature of the language. 😄 it would be good. I know Craig would like to take it further. am glad and he is a committed dude! i have over 437 github ideas i want to all roll over into mint + hw projects. As you know Craig is a really talented. I spent an afternoon with him at his place a while ago. A really top bloke. i got that feeling too, he has been helping me every other day when im stuck! top guy. the group has talent too, but like u said it depends in interest levels. Craig has taken my tec-apus miles ahead, he is smart. thanks for the chat. back to study. Ok chat again soon.
- Fri 2:01 PM. short ques; can u give me example of `\_` please. 
```
> :A 10 5 > ( 4"*.);                                                         
A 
00016                                                                         
ctrl l  
=>                                                                          
>  
A 10 5 > ( 4"*.);
```
- can the prompt appear over the output so can reedit the line? i should ask. one example of all commands please. especially after the changes. if you have time i need a tutorial will u pls. tab hangs mint. I've been busy today. I'll take a look. I think tab is supposed to do something so that's a bug. I will respond in more detail shortly. What do you need in the way of a tutorial. I agree there are relatively few examples of some features.
- `\_` may be experimental. I need to check to see if it works. The idea is to use it to terminate the execution of a loop. I need to check it but I think it terminates the command you are in even if it's from inside a deeply nested structure. Its conditional so it terminates if the top of stack contains true. in file changes.md, Stack Operations 
```
Symbol	Description	                                Effect                          Changes		
~	rotate the top 2 members of the stack ROT	a b c -- b c a	new name	was \R
```
- it still rotates top 3? maybe it should say rotate top 3 not top 2; typo? `\#5` and `\>` do the same thing, wasted code space? `\#4` and `ctrl p` (notes say uppercase P) both do same, waste code space?
- Sun 8:14 PM entering `:` or `;` with crlf echos crlf and cant do anything until hit ctr - p or ctrl-l to break out back to prompt.
- with `/`  `2 2 /..` get `0000 0001`
- with `4 1 /..`  get 00000 00004    is that right>
- with `2 2 /` then ctrl-p get `00001 00000`   i guess thats ok.
- with `>`  i think the stack retrieval is back to front? if we say `3 4 >.` thats like `3>4 = 0` ie false, but when we put `3 4` on stack it looks like `00003 00004` . so we call `>,` then it fetches first value off stack `4` then `>` then fetch `3,` answer `1` . what do u think?
- same for `-` stack recall is reversed like `3 4 - .` get `65535` . retrieve stack is 4 3
- why need ^H when we have backspace key already ? wasted code bytes
- Sun 10:43 PM have sent a link in your email to spreadsheet. `~`should say it rotates the top 3 items, its a typo.
- i have been pumping it into a spreadsheet also. Ok that's helpful. https://docs.google.com/spreadsheets/d/1uoJT1DG8Mu-oMqlK1f7USof6CF3R0vvWduXqJm4WmjY/edit#gid=0
- `^H` is literally backspace in ASCII so it's not wasted. ok thats good. you said every byte counts. the syntax `^` and ctrl are not the same.
Yes I'll look at any savings, if you see functions duplicated they probably aren't wasting space, just both pointing to the same code. ok.
`^H` is a convention meaning control H... I agree that's confusing. I'll avoid using that in the documentation. cool. 
- has `\\>` become `\>`. `\\>` is not valid. Maybe an error in the markdown .md file. Its `\>` . Which means OUT. maybe .md error. yep.
- `\>` is output. Yes it's an error good catch. Yes there is a lot of work to do, all fun. can u access that spread sheet link? Hehe yeah errors in markdown are a problem. `\` already has a special meaning in markdown; can be confusion. I'll try it now, ok. yep. i can see ur box moving, Yes I can edit it. I'm just using my phone but it works fine. i keep working in it and u can mark my homework, lol, or add examples if missing. mint is hot!
Thanks Stephen I will go over each one and confirm if it's expected behaviour or not. ok. I'm glad you're using it. That's gratifying. i will use it alot. I have a lot of projects lined up. i have seen the speed reduction so pulling asm code will still be needed, mix of both, mint works really well, amazing.
Yes it's about an order of magnitude slower. 4mz to 400khz? Which is ok for an interpreter but eventually it needs a compiler. Yes compiler, thats interesting. forth inc do that and any code not used gets stripped. Its still fast enough to scan displays but yes it would be possible to expand the code into machine code. expanding does that means faster? It will generally be larger but each instruction would be faster. Mint is small but each instruction runs 10 times slower due to the overhead of the interpreter. ok. so mixing mint with asm is still ok? Yes I think it's desirable to use machine code for performance critical sections. thanks
- i dont understand arrays `[ ]`, i make an array and cant cant see it with ctrl-p. Ok they are integer arrays. You probably want byte arrays `\[ ]`
such as `\[ 1 2 3 4]` . When you create an array you get it's address and length ie `3378 00004` .ok. Ctrl-p won't work, it's not on the stack, just the pointer, and length, so i can `@3378` or `[ 1 2 3 ] ' @ .` 1 . That's from memory, I haven't tested it but something like that should work. 
`
'
`
is drop. Yes, we want to get rid of the length, so drop fetch display. ok. Drop to get at the pointer. ok. does `@` need a suffix value? `@` is 	FETCH a value from memory, It just reads the integer value at the address. so `20(@.)` dumps 20 locations. `20(\i @.)`. i did 200(@.) and it crashed. lol. Not sure why it would crash bit consider that a bug. `\i` loop counter var. Yeah, the loop counter var needs to be added to a pointer to be useful.
my heads spinning. wow need lots of examples. I have some on my tests, can u expand on `\i` please. ur test ok. It would be good for you to learn how the tests work. ok. So `\i` is a pointer to a variable in the loop. were are they? files ? You'll see them with the extension test.Z80 
https://github.com/orgMINT/MINT/blob/main/test.FAST.z80 . there are a few test. Yes I think this one is the most basic. so u got the test then the answer. Exactly. so for the dummy i just need the explanation when stuck. Note that \\ means \ because of the assembler. ok. In the tests, So you have a lot of examples here. I used `$22` to represent the ASCII for tick symbol, cannot write it into this document as its a .md thing .... Again because it's the assembler. So `$22` means drop. ok. you would think ascii is displayed or interpreted the same. nope. Its the way that the assembler handles strings which is not sophisticated. My tests are Mint code stored as assembler strings. `$22` only used once. db ? db is assembler for define byte. so need string directive. then ds? Define space. Ill stop guessing. You tell it how much space to leave. Cstr defines a C string with a 0 at the end. A null terminated string. you didnt use ds. No but you'll see it in other files. Like ram.z80. ok. ram.asm ? I use it to declare space for stacks and things. 
Yes correct. my god i am a baby compared to all this. I only use z80 extensions on files i want to run. You'll learn some neat things in here 😄. but you  call in any extension into a running .z80 . Some are straight from forth. Yes correct. i see, its amazing how much work went into asm80. I found this as convenient when I accidentally run an include file, it creates a mess of unneeded files to clean up. Its brilliant. There's nothing else as good. wow, 
so you have the main.z80 and everything needed is called in, whats not get left out at compile time. Yes that's right. And the tests all run too so they have a z80 extension. I am very keen on the tests, they kept the proving that the code works. I could never interest ken in learning about testing. 
But they are essential in any assembly project. so it a quick way to test after every mod to make sure nothing is broken, cool. Yes it is the way a complex system like this can be kept going. They aren't perfect or cover every case. 
- ques on labels, `a.....z` and `\a....\z` is an extra 26. Yes. but some are already reserved. 
```
\a
\b
\c
\d
\h
\i
\j
```
- Correct, The rest are available to use in your code, and can make more like `\\a.....\\z` No. it said you could in the notes or thats a .md error.
In think it's a typo. ok. Its annoying that so many \ errors crept in. ok. so `\a` is just like a just extra same for `\A....\Z` extra. Yes. ok. 
`\A ... \Z` are currently unused in MINT. why did u make `\#1 \#2 \#3` etc. like `\#4` is same `ctrl-p`. It was only for low level operations. 
`\#4` is used by `ctrl-p`. so code can call it but not human keyboard. i see. So I see the `\#` numbers like operating system calls. Low level, speciality use only. I wanted to free up `\A...\Z` but I don't have any uses in mind. why not use double letters, `AA AB AC... BA BB BC` etc, or that breaks the quick ascii scan. Its a good question. an option for later. I think the language could be made much more readable like that I just haven't decided on the direction yet. ok. i need to practice arrays  and loops alot, i think that will make most of the code and i love the factoring. 
Yes you'll see some examples in  test.FAST.z80 . ok. They are certainly the trickiest to understand. ok. `\@` how to use it? Its a byte fetch. is it a hex address ? fetch from mem location, or a label? Fetch an 8 bit value, `\@ 0cff`. Whereas `@` will fetch a 16 bit value. If u use `\@` it will only return the lower byte. what value do u write after `@` ? You don't write anything after `@`. the notes say `-- val`, so is `--` is a value? Not sure I understand. `--` means "becomes" ? Yes. am confused. ok. `@` then `--` val. i see. Yes `a b c -- b c a`. how would i use `@` ? Before and after. `1000 @`
returns the 16 bit value at 1000. 1000 is the hex address raw? its Decimal. oh yeah it defaults dec. or use `#0800 @`. i see! i got confused between mint memory and real memory. `#0800 \@` returns the byte at #0800, one is virtual other real. These are all the same memory space, you can treat them the same. True, in variables you don't care where they are. ques `! a`; how do i know where is? you need to know where the variables are stored. maybe need a ctrl-something to display the values stored in `a...z`. Yes good idea. is it? Look in ram.asm to see the layout. You could write a routine to do it. I didn't add it for no good reason I can remember. ok. there is no code in ram asm, space holders. Yes. You can't fill ram from the assembler. i dont get it. The assembler writes to a ROM. oh you cant concatenate ram to rom, i see. It can't define data in ram but it can decide where things will get read and written. this is the memory real estate. Yes. i see. How to use, read a char from input; is input a port or kb, etc? It will wait for the keyboard or 
serial I meant. And put the char on the stack. 
- i have a telescope project where i will need dedicated serial ports one for terminal other for x.200 protocol; like asii control codes similar to cnc Gerber control codes. i will also need dedicated io to read x and y encoders that are dual channel. Right now? MINT is connected to the getchar routine written in the lower $100 of ROM. so i need a getchar linked to another port number? I agree, you can customise Mint. so wont be hard? but i have no idea hahah😂. The current approach is the simplest one possible so it can be made more sophisticated. Mint can be adapted. You probably need to talk to Craig about this detail. ok will do. me too your help is SUPER thank u for helping a dummy like me. you are top man, will love to meet u one day and Craig and more. Yes I would like that too. thank u John. good nite. am still here. When we move around more let me know if you are even in Melbourne and I'll do the same. If I'm ever in Queensland. Good night. good n. 
- 10:39 AM; idea, propose free up ctr-p for something else, ctr-l \\ listing all in one hit, eg 
```
contrl-L
>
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
```
- 11:05 AM; Well that's different from the way it works. Sure I can show the stack with a listing of the definitions. The last line is not a definition and doesn't get stored after it's run.  It gets thrown away. In my opinion a program is only the code stored in a definition. The rest are commands used to run definitions and these are not stored. The last line I'm referring to is `4a! 5a! ` ...Etc. I consider this a command not a definition. An immediately executed command. So to be clear, a program is a list of definitions. You can run a program by executing a definition. If you want to add command code to your program, put it in a definition. i thought lower case a to z was variables and uppercase was command. i stand corrected. Ok maybe my terminology isn't clear. There are immediately executed things and stored for later things. Definitions do not immediately execute they just get stored. Everything else is immediately executed. The immediate stuff is not part of the program. A program is a list of stored definitions. so a b c is more than a memory location ? I mean that when you do this `100 a !` . You are not adding to the program listing you are just updating a variable. If you do this
`:M 100 a !;` ; You are adding something to your program. To run it you have to execute the command M. aha, i see. so will the idea to get a group list with ctr-L work? or is bad idea bcoz its in flux. a or b can change during execution, or else ? Its just a design decision. You can't list these immediately executed command because they aren't stored anywhere after they are run. i think i get it, so i but 4 in to a! then run A, then a! is destroyed, sent, put... I can explain it this way: when you type a line of text in it gets stored in a buffet. It then is executed and the buffer is reused. Buffer; If while executing this buffer it reads a `:` it knows that it's a definition. It reads the next letter let's say it's A , it remembers this and copies the rest of the definition to somewhere in memory . It stops copying when it sees `;` now you have a definition stored for A which you can run later. The buffer is then reused. So `:` is a command but it's effect is to store something and not run it. So I consider a group of stored definitions to be a program and control-L lists these stored definitions. There's nothing permanent stored in the input buffer, it's always being overwritten. What you are thinking about is keeping a history of past executed lines. This would be possible (think of how you can bring back lines from the Windows command prompt) but I haven't implemented this. I thought it would consume your limited memory too quickly. It could be done but I think stored definitions are the things you need to store, not transient commands. ok thanks makes sense, thanks. 
- I tried;
```
:A 2 1 > a(x);
4 a!
A
```
- wow alot of xxxxxx's maybe bug? i wanted to loop and print 4 of x, ie xxxx. its Not a bug `:A 2 1 > a@ (x);`. You wanted to loop the value in `a` instead you looped the 16 bit address of `a`. omg sorry. yes! It takes a little getting used to. It's the same as Forth. i thought `a@` would have dropped the value on the stack and that value is used as loop counter, why did the address of `a` get used?. so what is the right way to write it ?
I tried `:A 2 1 > a@.(x);` got `00004 x` . when i press ctrl-J i cant edit the line other than back space, also if i have more than one command it only edits the last one, eg `:A...;` and `:B,,,,;` . it edits B not a choice. i fixed it lol, `:A 2 1 > a@"(z);`. The only way to edit is backspace. this works now....
```
MINT V1.1                                
> :A a@(z);
2 a!                                   
> A                                      
zz                                                                              
```
John- Yes! sj- I thought it would loop the memory address times. `a@.` Will print 2. So it's like `2(z)` then `a.` Will print a memory address.
then `a@` pushes 2 on the stack, `a` pushes the address of `a` on the stack....ah ok, i see. The edit stuff should ask you which definition you want to edit. Do you get a ? Prompt? ah nope, just tried again, i put in A and B, ctrl-L can see both, ctrl-J it brings up B right away. Ctrl-E . Ctrl-J just brings back the last one. Control keys; 
```
Symbol	Description
^B	toggle base decimal/hexadecimal
^E	edit a definition
^H	backspace
^J	re-edit
^L	list definitions
^P	print stack
```
- oh yes it works now, it did hang so that was issue. Use control-E (^E is just notation, confusing). oh Maybe not hanging, you didn't know it was asking you for input, i press ctrl-E then get ? then i add `A` enter and brings it up, great, nice! Yes you need that 😅. maybe me lol. Sorry it's not fresh in my mind at the moment, even I have to look things up. sorry. No problem this stuff is exactly the kind of stuff that new users have to go through. So it's good to hear. it proves am trying, lol, am all green thumbs. No seriously it does, I feel that the language has a lot of challenges that could be fixed with better syntax, Things like a should just return its value, you don't need it's address most of the time. Stack manipulation could also be simplified, But these are just high level thoughts at this stage. i see. i pondered this about retrieving the stack, 2 3, recall 3 2, so if i do a `/` it treats it in reverse to call it off the stack, ie, `2 3 /` is literary 2 / 3, back to front of stack 3 2. Yes it can be a bit confusing. That's why variables are usually easier to use. Try to keep the number of items you use on the stack to a maximum of 2 or 3. Use variables to store temporary ones. 
ok. 
Tue 10:35 PM re https://github.com/orgMINT/MINT-cookbook/tree/main/02-6-digit-light-chaser; i dont understand this. `#40|` ensure that bit 6 of the selector byte is high, 40 hex keeps bit 6 high. Bit 6 is used by Craig's bit bang interface so that's just to stop noise going out on the serial line. so it logical OR's 20 and 40 to lock bit 6. ie `#20 #40|,  gives 0060` . Any value ORed with #40 will set bit 6 high. oh yeah, its the only bit thanks. wow thats convenient thru the number range. i was used to masking with AND and now OR is useful as in `|` has a whole new meaning. nice trick. so the range is `1 2 4 8 10 20 40 80 100 200 ...` Yes OR is kind of the opposite process to AND masking. it sets things to 1 as opposed to resetting things to 0. 
- this was weird 
```
:A B |
:B a@B@;                                                                      
:C ??;                                                                        
A                                                                             

MINT V1.1                                                                       
                                                                               
?                                                                             
?                                                                             
?                                                                             
```
- I was tying to take input to feed a b but didnt type it right then executed C and it reset MINT. am i using `?` correctly?
```
.....                                                                         
00012 00013 00049 00000 00000                                                   
?12                                                                           
=> 00013 00012                                                                
?                                                                             
22                                                                            
=> 00013 00012 00050 00022                                                    
? 22                                                                          
=> 00013 00012 00050 00022 00013 00022                                        
```
- whats the extra numbers on the stack ? No idea what you are doing. am just reading input with ? the ctr-L, in the stack is extra number. 
do you mean `? 12` ? Will take input and then push 12. If you hit enter then you'll get `13 12`. Its on the stack because carriage return is 13 in ASCII. 
oh, what the proper intended use of `?` then? i want the program to ask for input. To get a key press and put it on the stack, Yes, You send
`: A ? a! a@ .;`. i tried it and it terminated at one input. 
```
:A ? a! a@ .;                                                                 
A                                                                             
00050                                                                           
```
- Yes it just collects a single key press, oh i thought it reads input, is just go, or no go, on or off, binary. No just a key. You need to write a routine to read a string. oh my head hurts😭 again, must be learning, `:A ? .;` , it displays ascii code for the key? Yes. i type A the 1 get 49, i have to check ascii table, but you know it of by heart lol. So you know 49 is the ASCII for `1`. If you had used `,` instead of `.` You would see it in hex
`1 is #31`, `2 is #32` . I suppose a more intelligent ? Could have read a string into the buffer and returned a pointer to the start of it and a length. ques how to increment a auto and display them all, oh, a discovery ?. Ans It would be a different routine but maybe more use than the current one. Just because to write that routine in Mint is a bit of work. and to write it in mint itself is better, dont need more primitives. Agreed. Its a challenge though. The easiest way I can think of is to store a pointer to the buffer and loop around getting each character and writing it to the pointer. Incrementing the pointer and looping again. It should stop when it sees a delimiter like carriage return but it might be able to detect any specific character (like space). This might be an argument for having a nicer primitive 🙂 Mint is still a tricky language. A bit easier than machine code but still harder than a higher level language
-another; `:A \c ?` increment `\c ` or \~`; `\h` in there somewhere, so its a hard one, its not me. Hmm `\c` might be useful. I think it might only point to the start of the buffer. Can't remember. thats ok can chew this another day, i am working thru the spreadsheet trying to understand it bit by bit. Yep That's great. i love programming!! should have made it a careers, got badly sidetracked, oh well at least i can get good at mint and asm. Nothing stopping you now. But I hope you also use high level languages. These low level ones are heavy going. JavaScript and Python are good to learn. python have tried not much progress.
- how to increment say a or b in mint? `a@ 1+ a!`. oh thats simple, and inc a loop? put this `( )` around it, ie `:A a@1+a!;`  `A(,,,,,,)`. How many times are you looping? Because that's what you put at the start of the (). If you don't know then you need an infinite loop which breaks. And you put the increment code inside the loop, ie `0 a! 1000(A)` then as inc you test it to break. Yes. Using `\~`. ok ill try, btw i just tried `90000() vs 300(300())` and the second ones slower. Yes a bit I guess. How much slower. `2 1 > \~`. twice as slow. nesting is bad ? Right that figures. Yes because each loop has overhead. The first example is running as fast as possible. Nothing to do. The second loop repeats the overhead of the loop 300 times. Every extra instruction in an interpreter is overhead. This is noticeable in loops. i see, flattening things out is better; unrolling. Yes but speed isn't everything. Solve the problem the simplest way first then look at how to speed it up. i did `300(300(300())) vs 27000000()` the second one is fast. 
`27000000000()` Yes. Empty loops are fast! nice. 
- Wed 11:55 AM HI when u press the hex pad on the tec1d, the 74c923 chip sends a NMI, can mint be coded to catch this like the MINT "?" command and put it on the stack? my tec-scope may need this to choose different features of software, or is this redundant ? It would be possible. Right now `$66` is doesn't do anything but it could be used to put the key in a memory location. Mint could then monitor this location to create what you are asking for. 
Craig has mainly decided what goes into the ROM below $100. thanks. 
- HI John, Craig help me prog a ROM all good, but the tec1-group is only holding ver 1.0. and CJ said he was not even aware you are upto 1.1 with fixes. when u have time could you upload 1.1 with fixes to the tec1group. the other thing i noticed there is code for simulator and code for tec1 meaning one runs in asm80 and not on the tec. a little note on how to set it up would be be nice or its probably noted somewhere. The TEC-1 group is certainly out of date. Better to use orgMINT. I think MINT should be removed from the TEC1group. No point having multiple versions. true. how is the config file and settings to make it run from rom rather than asm80. is it intuitive? just leave a link in tecgroup pointing to orgMint in case. Mint doesn't currently run on the simulator. I haven't thought about getting the bit banging to work on that. I mean the wicked TEC-1 emulator. Not sure if that's what you mean. I invited you as a contributor to org MINT. oh thankyou am sure to kill something lol. not wicked, the sim of asm80. maybe just leave out the asm80 machine config file and add in bit bang, uncomment bitbang, ill try. You can't damage a version control system. That's the point of version control. I can't run the bitbang stuff in ASM80, it just doesn't have the configuration. It doesn't emulate enough of the hardware. so i cut and past it in and comment out the rest? But it works on real hardware as demonstrated by Craig. He only uses the terminal. I only use asm80 with 6850 emulation. i see. Also Ken Boak makes it work on a rc2014. Not completely sure what he does, the only thing Mint needs is an implementation of getchar and putchar subroutines implemented on any Z80 computer. 

- Mar 24, if u forgot with array, can u list them ? What do you mean? If you lose the address it's lost. i put some `\[ 2 3 4 5]` and some `[4 5 6 ]` got busy and forgot what i put in the array, was there a like ctrl-something display them. No. so its chucks away? These things get allocated on the heap but it's a big pile of data. You could scan through the heap until you find it again but I don't keep track of the start or end of each heap item. ok. they all around `#0Dxx` ? Yes. thanks. can i clear the heap ? Yes. how? `\g@'`. The `\h` variable is the current top of heap. Reset that value to the start address. so `\h@'`? Correct. cool. You can subtract the last thing you stored on the heap if you know how many bytes it is. This is a very simple heap system (like Forth) . Its up to you to manage it. how many heaps are there? if i make 2 of [] then 2 heaps or is it overwritten or appended? If you make 2 arrays they will both be on the same heap. One will start after the other one. oh! There's only one heap and this represents all the available and unused memory. The heap stores arrays, strings, and even function definitions. so everything gives back a location and size? Yes. Well you can work out the size used yourself. Get the value in `\h@` and save it. Now allocate an array, string or command. Subtract the old saved value from the new value of `\h@`. Normally `\h` continues to increase until you run out of memory. You can reduce it yourself any time. Its just a pointer variable. 
- hi what is the `\N` ? The relational commands are used for branching and conditional execution. eg, `:T 3 < (\N Less that 3!);` . so is `\N` same as `\$` ? crlf? found answer dont worry. cool. Yes it looks like it got missed in the change. There should be no commands any more defined between `\A` and `\Z`. 
- why is `\(` ? MINT also provides the ability to perform an IF...THEN...ELSE... constructions by using `:Y 100 > \( greater than 100 )( less than or equal to 100 );`. but `\(` hangs in ver 1.1. Hmm yes another documentation fail. I simplified it. Its now `x@(true)(false)`. If you have two sets of () then the second one is for ELSE. They need to be right next to each other, no spaces. Q do I ask cj to roll me a ver1.1 with bitbang ? i think u said yes last time. Ask him to take a look at it. It should just be a case of adding the bottom $100 to the ROM. I need to talk to him about 1.1 but it shouldn't be a big change from what he has done before. He is aware that I made some changes but I guess didn't know I had gone to version 1.1. 
- sorry i dont understand `x@(true)(false)`, sorry, recall mem()(). 
```
0 x!
x@(true)(false)
```
- so If x contains 1 it will print "true" if it is 0 it will print "false". The (space) is important. i tried, i always get false, wait, i typed it wrong, sorry. tab hangs again lol. Ok not sure why tab is faulty. That's ASCII 8. I'll look into it. Am struggling with `\i` and are these `\_` `\~` the same and how do they work? i have tried your example, am confused. the `\b` base flag. I did a ctrl-b then `\b@.` its `00001`. ctrl-b again then `\b@.` its `00000`. so i see its toggling the flag. is that right ? i think thats right? i need some same code for `\_` and `\~` pls. i did a `\_@.` and it hangs. I think I need to work more on those so both of us are clearer. I think `\~` will just break your current loop. I came up with `\_` to solve a specific problem so don't worry about it for now. the `\b` base flag. i did a ctrl-b then `\b@.` its `00001`. ctrl-b again then `...` . Correct. ques, there is still some others as well, like `\i`, the slash group... `\?`, `\d`, `\(` is dangerous. At some point I'd like to take you through a code walk through. I think you'll get something out of understanding how the execution model works. It'll also help jog my memory of some choices I made. I need to clean up a bit obviously. nice, yes pls. yep. Ans- `\i` is useful, It gives you the counter of your current loop. oh loop counter variable, i tried but failed to make it work, it would slow the loop. Ans- try `100(\i@.)`. ah!. or `100(\i@. 10(\i@.))` You can see that `\i` is referring to two different counters here. The inner loop has a different counter to the outer loop. yes i see. but why count a loop ? have <>= already. `\i` is a convenience, saves you from creating another variable to count. ok. Also you can write to it and change the number of loops. So if you kept setting it to 0 it would loop forever. Let me give you a quick internal idea of loops. yes pls! ok see `10()`. When you enter the loop `(` it pushes it's current address (the address of the Mint instruction pointer) on to a special stack. It also pushes the current top of data stack on the special stack. It also pushes the value of the counter variable 0 on the special stack. This stack is only used internally for tracking loops. When your instruction pointer (IP) gets to the end of the loop `)`, it looks at the value of the counter variable and compares it to the number of loops it also stored on the special stack (the limit). If the counter variable is less than the loop limit, it gets the value of the start of the stack and sets IP with it. It also increases the loop counter by one. If it's at `)` and the counter variable equals the loop limit then it pops the 3 values from the special stack and continues normally. So you can see the counter variable is built into the way the loops work but it's also available for the programmer to manipulate. wow! Also `\i` is not really a variable, it's a function that returns the value of the current loops counter variable
You sent. useful! these are the basis of the \group to break out counters flags etc? Yes. This is drawn heavily from Forth but the loops are slightly simpler to use. Forth has like 3 different loop types. This one is like a DO loop but you have to always count up from 0. 

- so `\_` `\~` is useless ? I'll check but I think `\~` used to be called `\B` and is useful for leaving a loop early. ques - just count out loop early to leave, why was `\j` outer loop counter variable removed ? True, but I think it will skip everything after it inside the loop so it saves you from needing to put an if statement around the rest. I agree that it might not be that useful. Its most like the break command in C loops. ques- outside not control inside; ah is see. And `\j` was removed to save space in the ROM, no other reason. You can easily write your own J in MINT ie
`:J \i 6 + ;`. ok. Based on the description I gave earlier you can see that the address of the outer counter variable is 6 bytes (3 words) higher than the current counter variable. They are stored on a special stack (called the loop stack) which always grows down in memory. Yes, and you can see that the outer outer counter is + 12 bytes (see .lst). MINT is really just a kind of assembly language for an imaginary machine. Let's do a zoom session and we can go over the whole listing. 

- Detailed Explanation of Z80 MINT, https://youtube.com/watch?v=m66y6C54Cds&feature=share

//////////////

Apr 3, 2022, 11:17 PM
You sent
i got ver 1.0 and 1.1 running boot from rom with bitbang on tec1d. but found arror. lower case alphabet goopy. upper case ok.
You sent
John
I wonder if it's the protocol
John
John Hardy
6 bit or 7 bits
You sent
ooph ok  can try that
You sent
so 4800 7n1
You sent
or 6n1
You sent
only goes to 7n1 on terminal, same issue
You sent
but upper case works
You sent
or bingbang side
John
Yeah I think Chris might be able to assist. I'd been looking at the communication protocol first
John
John Hardy
Craig I meant
You sent
or i goofed the blend of gils
You sent
files
You sent
ok ill try cj
John
John Hardy
Uppercase only needs 6 bits
You sent
its cools doing math and loops on real tec1
You sent
oh i see
You sent
lower is 7
John
Yes
John
I'm not saying that's the reason just that it's a clue.
John
John Hardy
Look at an ASCII table to see what I mean
You sent
ok
Apr 4, 2022, 8:20 PM
You sent
hi is it me or.  i just cant find were we upload stuff onto tec FB. has fb changed again?
Apr 4, 2022, 10:33 PM
John
John Hardy
Not sure. I haven't looked for a while. It should be the same
You sent
ok
Apr 6, 2022, 11:12 PM
You sent
hi john am Minting PWM, the ```?``` takes the ascii of input, is there a quick way to inout the actual number of that code , like 1 is 49, so how to shortcut it to 1, or do i have to write a routine
You sent
input*
John
John Hardy
This want to input a number? You'll need a routine.
You sent
coding for pwm, making delay toggle io. then scaling the delay
John
Numbers are #30 to #39 in ascii
John
John Hardy
So is a single digit ok?
You sent
yes for now, rather 1-255
John
John Hardy
? #30 -
You sent
what is the 
-
John
John Hardy
Subtract
You sent
so input the byte take off 1 result in actual numbe
John
John Hardy
So if you hit 7 on the keyboard, ? Will put #37 on the stack
You sent
so i need to convert the ascii code to base 10 number
John
John Hardy
Yes. Subtract the ASCII for '0' gives you the number value
You sent
0 is 48
You sent
#30
John
John Hardy
Use hex it's easier to understand
You sent
ok
John
John Hardy
But yes you can subtract 48 or #30. Same thing
You sent
true,
You sent
aim is to make a pule width ratio, 1-9, 2-8, 3-7...
You sent
pulse
John
John Hardy
You need to make sure the ASCII is in the range #30 to #39 as well in case the user types an invalid key
You sent
so if i use 1 digit then its only 1-10 steps
John
Ok
John
John Hardy
0-9
You sent
what if go 255 steps
You sent
incements
John
John Hardy
So a better routine takes more than one char
You sent
howto?
John
And stops at the first non number
John
John Hardy
Its a bit more work.
You sent
so i have to add the ascii and subtrc a larger num
John
You need a variable to store the total number
John
John Hardy
You multiply the total by 10 and add the new digit
You sent
? #30 - 10 * a!
John
Total = 0
Input '1'
Total = total * 10 + ('1'-#30)
Etc
John
Yes
John
John Hardy
My code was not Mint
You sent
lol
You sent
u hand me
You sent
had
You sent
sudo
John
John Hardy
I hope it's obvious, yes pseudo code
John
John Hardy
John unsent a message
John
John Hardy
a @ 10 * ? #30 - + a !
You sent
ill try
John
John Hardy
It needs to be in a loop
You sent
soo for 255 3 loops
You sent
2 5 5
John
John Hardy
I think we discussed the problem before. We could add numeric input to the language. It currently isn't a primitive
You sent
just needs a routine. so it could ne a built in  mint scipt
John
Sure
John
John Hardy
One more idea is to input as hex digits
You sent
that would save code effort as its a feq task
You sent
but i like the challenge
John
John Hardy
I think it would be a good learning exercise.
You sent
add to the tutorials
John
Its a medium level programming task. Not hard but not easy
John
John Hardy
Agreed
You sent
i have approached mint like a pocket calculator and its not, it really is low level
John
John Hardy
Yes it's a kind of imaginary machine code
You sent
ok ill have a crack at the code, am sure will fail . ill try and make it for 0-255 or 0-FFFF
John
John Hardy
Yes break it up into several commands. Don't try to do it all in a long command
You sent
You sent
You sent
love this stuff!!!
John
John Hardy
Each one can be tested separately
You sent
indeed another gem
John
John Hardy
I will help but you'll learn a lot just trying
You sent
concatenate
You sent
yes dont give it away just yet
You sent
see what a noob comes up with
You sent
lol
John
John Hardy
I'll let you try because it would be a good tutorial
You sent
yep
You sent
ill report backk 2morw
John
And we might discover a better pattern in the process
John
John Hardy
Ok then
You sent
maybe
You sent
ill play with it now
John
Cool.

I suggest you start with a command for is this a numeric digit?

I mean is the char between #30 and #39
John
You can use this to terminate the loop
John
John Hardy
If it's not numeric
You sent
ok
You sent
oh just discovered something
You sent
if u do ```?``` the crlf, then . u get the ascii, but
You sent
if u
You sent
```?333<enter>``` the 333 actualy goes on the stack, wow
John
John Hardy
Yes the crlf should also be on the stack I think

13 333
You sent
nope
You sent
oh ll check
You sent
yep
You sent
333 12
You sent
333 13
John
John Hardy
Ok I guess that's right 😂
You sent
wow so dont need the code, lol shucks no chalenge mints too good
John
John Hardy
There may be some counterintuitive things
You sent
its not good with letters, eg 
?e..
John
John Hardy
Yes I think you need to understand what's happening with

?333

Its 

? Followed by 333

That means wait for input and then push 333
You sent
oh ur right, my bad
You sent
back to the drawinf bord
John
John Hardy
Yes we need to write something more clever to solve this common task
You sent
ok
You sent
whats the command again after i push a num into say a! , is it a@.   ?
You sent
12 a! a@ .   result is 12 ?
John
John Hardy
Yes
You sent
ok
You sent
i thought i got bad result
John
John Hardy
a @ means the value "at" a
You sent
ok
You sent
why this dont work 
:A `enter num 0-255` a! a@ ` you typed` . ; 
You sent
scratching
John
John Hardy
Need a ?
You sent
```A 23``` does not give 23
You sent
?
John
John Hardy
23 A
You sent
oh reverse
You sent
sorry
John
John Hardy
A works on the stack
You sent
revse polish
John
John Hardy
Yes
You sent
yep. mybad
You sent
this is cool
John
John Hardy
Bass ackwards
You sent
lol
You sent
good pun
John
John Hardy
So think always about the stack. Your routine use the stack and return to the stack
You sent
yes
John
John Hardy
? Is different because it reads the keys directly but returns the value on the stack
You sent
yes . i tink is sinking in, oh bed time. thanks for chat and help!!
John
John Hardy
Good night. Chat again soon
You sent
nite!! thanks and yes pls
John
John Hardy
Any time
Apr 8, 2022, 4:14 PM
You sent
am frustrated. i wrote a small program to do that /\\\\/// maze map in mint. i was in infinite loop. reset to get out. lost the program. spent last 2 days trying to remake it. fails. 😞
Apr 8, 2022, 6:27 PM
John
John Hardy
Volatile memory is a real problem. Unfortunately Mint crashes.

The way Craig did it was the paste the text from a text editor window into terraterm (his terminal program). To make this work, there is an option to slow the pasting down to a few dozen chars per second. That way the tec-1 on bit-bang serial could keep up.

Talk to Craig about the settings he uses
Apr 10, 2022, 11:46 AM
You sent
HI made a simple sudo random generator, a! is the seed. run once each time works, run as 10(A) fails as in it repeats same answer.
You sent
``` 10498                                                                           
A                                                                             

20994                                                                           
A                                                                             

09218                                                                           
A                                                                             

18434                                                                           
A                                                                             

04098                                                                           
A                                                                             

08194                                                                           
A                                                                             

16386                                                                           
A                                                                             

00002                                                                           
10(A)                                                                         

00002 00002 00002 00002 00002 00002 00002 00002 00002 00002                     
                                                                              

:A a@ " * } " a! . ;                                                            
                                                                                
> 10(h)                                                                       
hhhhhhhhhh                                                                      
10(A)                                                                         

00002 00002 00002 00002 00002 00002 00002 00002 00002 00002                     
              ~~~
You sent
i think this is a bug
You sent
i did this in emulator will try now on tec1
Apr 10, 2022, 1:15 PM
You sent
I think my code is crashing the stack
Apr 10, 2022, 5:25 PM
John
Pretty sure it's not a bug
John
10498 10(A)
John
John Hardy
I'll be back later.
You sent
Apr 10, 2022, 10:17 PM
John
John Hardy
I don't completely understand what you are doing. a needs to be initialised

10498 a! 10(A)
Apr 10, 2022, 11:02 PM
John
John Hardy
100 a! 

a@ "        \\ 100 100
*               \\ 10000
}  "             \\ 5000 5000
a!              \\ 5000
.                \\
You sent
this works.. fun!!
You sent
:A 7 x@ * 3 + " x! 32555 > (`_`)(`|`);
:B 10000(A);
John
John Hardy
Ok so that looks good
You sent
now realise so many ways to do sudo random, fun
John
That's great!
John
So you've worked out what you need to do
John
John Hardy
Usually it's about breaking things down into smaller and smaller pieces so you can test each piece independently
You sent
so true, i kept overloading the stack, lost in loops, or mint freaked
John
Yes loops are a real weak point
John
John Hardy
Putting the inner part of a loop inside a command (as you did with A) is a good practice.
Wed 5:18 PM
You sent
HI am trying to make the spkr buzz at a freq, i can see chip select at the 138 port but nothing out of spkr. its on bit 7 so thats #100.
You sent
```
You sent
:B #100 1\> 1000() #0 1\> 1000() ;
:C 10000(B);
You sent
still scratching
Wed 5:56 PM
John
John Hardy
I'll take a look later but it looks like you're on the right path
Wed 7:01 PM
You sent
Mon 8:46 PM
You sent
HI I know Brian had a go at deciphering it. could i request a detailed explanation of https://www.facebook.com/ken.boak/videos/235016715376763    pleaeeeeezzzeee.

TEC-1 Z80 Computer Group
Written entirely in just 9 lines of MINT code, running on a Z80A with 4800baud serial link.

Have a Merry (MINTY) Christmas!
John
John Hardy
No way. Sorry. Ask Ken. Its a nightmare
John
Unfortunately it's in old mind

\E is now \,
John
\N is now \$
John
John Hardy
Old Mint
You sent
oh right yes best see his git if he has docod it
You sent
ill try and decode it if i can fid info
John
John Hardy
Yeah. I mean he's definited each letter as a byte array. Each scan line takes a different slice. The code is not designed for readability and I've forgotten the details.
You sent
oh'i found banner stuff in https://github.com/monsonite/MINT-Documentation/blob/main/MINT_examples.txt

GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
John
John Hardy
Great.
You sent
ive been wanting a array example nice
John
John Hardy
It would be good to rewrite in a way that made how it worked clearer
You sent
ill try that
John
John Hardy
It looks like a good exercise.
You sent
Write to John Hardy




