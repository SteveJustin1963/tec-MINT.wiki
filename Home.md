## PL-230 USB to Serial Bridge Controller

![image](https://user-images.githubusercontent.com/58069246/216931385-7c14f5cc-74fb-42ab-b946-4547bc9eb3cd.png)

![image](https://user-images.githubusercontent.com/58069246/216930695-dfb40fdd-ad66-4d15-afe1-1513aa5bae69.png)

![image](https://user-images.githubusercontent.com/58069246/216931261-58043ea1-3b5d-452d-ad19-9cbc28868098.png)

- https://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41
- https://www.prolific.com.tw/US/index.aspx



### Jan 2021 By John Hardy
" I've been talking a bit with Sandor, the one who wrote C code that code you were trying to understand a few months ago. I agree we need to bring it to the z80. It's much simpler than Forth to implement. For its code size, an experienced programmer could z80 it, in short time. He kept sending me cryptic bits of code until I decided to start paying attention. It's a nice little language it's just interpreted not compiled, so it's not really a Forth but it shares a lot in common with it. It could be made as fast as Forth or faster with a bit of work. I think it might be a good candidate for programming the TEC-1 (although the serial io problem remains to be solved). That sample C code he sent is ridiculously compressed and stripped of any helpful variable names but the execution model it uses is incredibly simple because it only works with characters (with a few exceptions), this means that everything, commands, variables, user defined functions are just one character so they can be looked up in a table with 127 slots. This makes the reading from the input and the looking up of the routine to execute very simple. You devise your own functions with {X .... }  And all that does is put the address of the body into the table so that when it sees X, its just looks up that address. Because it's interpreted, it executes the source code, not any compiled code. Anyway I wouldn't bother trying to understand the code he gave you, you need an expanded and commented version. 


Brian linked to a `STABLE`, he refactored the code so you might want to look at that.  Meanwhile I have written a version of it in JavaScript called ts-stable which is https://github.com/jhlagado/ts-stable or a working version of it running here https://jhlagado.github.io/ts-stable/  . I'll be working on some things related to this. I think a Z80 version once I've finished playing with JavaScript and C versions. jhlagado/ts-stable in github.com


How to run Forth in RAM from 800-3000, 6 stacked 2k ram chips? what is the correct config for constants.z80 file? There is a series of constants declared in a file. It could be moved up into ram but serial communication is still needed. Right now that's expecting a routine at 38h because of interrupt mode 1. Forth is written to start at 0 because that's where reset puts the PC, but if you can jump to 800h then the code could be moved there. 
I can test all this but what about the interrupt vector problem? There are ways around this, then but interrupt mode 2 is fairly complicated. 


What's the way to find each code block for each Forth word to use in subroutines? Each Forth word has a label with its name on it. So the name usually follows the ASCII chars in the word. eg, add word is called PLUS, the multiply is STAR etc. it's easier to call machine code from Forth than the other way round. I can explain the way the Forth engine works over a Zoom chat (see below). Basically you have two pointers HL and DE which point at the current and next instruction. You need to set it up right before you call a Forth word and getting back again. Also Forth has special uses for the BC and the IX registers. So write your level routines in Forth and only call into machine code routines when needed to speed them up. When I implemented Firth I was still pretty much a beginner in the language. I'm currently working on an updated and I think better version of Forth to run on the Z80. The goal with a little help on the hardware side from Craig Jones is a practical Forth development system. 


Zedforth, compiles to 4.5k ? I'm not sure what the final size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. this will be a more complete Forth than Firth. although I may mix more of the code between the two projects to get the right mix. you should be able to read the zedforth more easily, this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor, it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free Forth documents and charging money for them). I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable. my plan is for a series of posts on how zedforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 but not until I've got it running on real hardware. Nothing abstract or simulated. ZedForth is tiny because it's mostly empty! It's under active development at the moment but it's really unfinished so don't infer too much from it just yet. I am writing this the "right way" this time but using Test Driven Development (TDD) strategies as much as possible.  It would be worth checking in every few days to see the progress if you're interested. Start by looking at TEST.Z80 and I'll be adding to it piece by piece. For a more complete Forth take a look at STC-Forth, which I think you will find more understandable than Firth. It doesn't use weird macros and s.t.c. stands for subroutine threaded code which is a little less mystical than direct threaded Forths like camel Forth. It's really just a bunch of subroutine calls. After getting a fair way down the track I started thinking that these Forths I was building were not performant enough so I started to look closer at my design decisions and started comparing and measuring different execution strategies. I have now decided that trying to design the fastest Forth available for the z80 is a worthy goal. Forth is basically a compiler so I'm wanting it to generate a better quality of machine code that runs fast. I really hadn't been concentrating enough on this performance aspect until now. I'll be presenting something at this month's Forth 2020 meeting. I'll send you the video of its any good. This is all part of a project that I'm doing with Craig Jones, although he is probably running out of patience with me. ZedForth is my third attempt. I hope to get out of this cycle of writing and rewriting Forth! Eventually we will have a decent Forth so that people can stop running BASIC 🤮.


More forth chat needed in tec1 group! combined with hardware, concatenates `: code ;` then projects will grow. Yeah a Forth style assembler is really needed. They exist, normal assembler is so under powered when compared with Forth but Forth is really just a fancy macro system really. btw Z80 has some hidden features such as a 3 way `out()` , it can output three bytes simultaneously on data and addresses lines. yes that's one of those weird z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. One of the tedious things about assembly for the z80 is that it has over 700 instruction that really dont do all that much.  you could imagine a series of Forth compile time words that worked more like this, or something. We need to think about this more. 


Test drive Zed yet? Good question! 🙂 Still a week or two away. I've got most of the parts in place but right now it can only run tests, not the command line. But it will be faster. You can see I've started a series of posts on the assembly language that is backing it. I'm preparing a talk for this week's Forth 2020 zoom. I would have liked to have finished it of course. It just takes a while in assembler. 


Chuck M is not at all interested in 8 bit systems. He's not even interested in standard Forth but his more recent dialect. Forth is really most comfortable on 16 bit and up (he designed it on a 16 bit minicomputer originally). zoom for Forth group; There will be two hours of presentations, Chuck as a guest first then after that informal chatter but I know it will be very late by then (1am). I'm still working on my Zedforth version. It's progressing. I will continue documenting, you will have a better Forth to learn from ZedForth. It should end up a lot faster too. but it's not finished yet. The only way to run it is to run the tests. I'll create main once everything is in place. Still missing a lot of the interpreter. This is `Test Driven Development`. Write a test for a piece of functionality which fails (because it doesn't exists yet) and then write as much of it as needed to make it pass. Then write another test... repeat. It builds up code, is better tested, needs less debugging to get it working. I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). You can understand the tests. They are in files ending with `.test.z80` . The process is;

```
_test
.... Some code you want to test here
_end
.... Some code that pushes values on the stack
_expect "error message if test fails"
```

The test runs and leaves some items on the stack. Calculates a checksum. The next bit pushes the values that the code is expected to leave on the stack. Calculates a checksum. If the two checksums don't match then abort and print the message. Otherwise run the next test. The checksums are a number that represents the values pushed on the stack and the number of items pushed. The documentation is out of date. The main thing is that the z80 stack is used for data (not addresses). The return stack is pointed to by `BC'` (the alternative BC). I use `BC' DE' and HL'` heavily for execution. Meanwhile I use HL for the top of the data stack, saves unnecessary pushes and pops. IX, BC and DE are spare. I use IY as a fast way to jump.


Zoom update. It was a bit of a train wreck for the first two hours unfortunately but we did manage to get it into a proper q&a session eventually. I was a bit annoyed at the beginning tbh. there will be a video uploaded in a few days.  https://youtu.be/zMfdef-nYGY   . The GA144 Powered by Lemonade-Bleach Battery. This is Chuck Moore's last Forth chip, the GA144. It's so low powered you can run it from a battery made with lemon juice and bleach.


Mint is going to rock the TEC-1. or at least I hope you'll like it. It's very close to complete and should run on a classic TEC-1 even without a 6850 ACIA. I know Ken would have liked to post something but I told him to not make any announcements until we have video proof of it running on the TEC. Hopefully we can get people interested enough to try it. It's kind of a TEC-1 exclusive right now 😂 but obviously it can be made to work anywhere. It fits in just 2K and you can imagine how much squeezing I had to do to get it to fit! I think it's going to be pretty fast and will run with bit-banged io. Craig is working on that part of course. Ken Boak and I are working on the documentation.  https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md   . Ken B did a great first draft but we are now working on better examples. I think this current document just shows you the basics of stack manipulation and arithmetic but now I've got Ken working on practical projects and the result is getting better. GitHub - monsonite/MINT-Documentation . My contention has always been you need to use the language in order to understand it. Yes otherwise you're just narrating a language specification. The Mint language as you know started out as Ken's little language, but I've basically taken over the entire project and turned it into a very cut down Forth. I used my experience implementing Sandor's STABLE language to fix the original MINT but all the really good ideas come from my experience in writing Forth systems. The result is pretty impressive. It even comes with a few things that Forth doesn't have out of the box like arrays. It's a batteries included language. 


APL style ? I confess I still need to study APL but I have been inspired by other array processing languages so it's easy to write, reduce, map and filter routines. I like APL, it has that roots feel. I like the idea that its all arrays based. I feel there is something cool about that for small languages and all the characters are weird. You can see how to reduce an array here https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md . APL has a passionate following like other unappreciated but powerful languages. B Ulmann does great things, Bernd wrote his own APL style Forth language. I still need to make MINT more powerful to handle bigger projects. At this stage with the 2K limit I had to leave out some features. I'm working with Craig to then design it to work with 8K. Then I think it will be very capable. Even now there are parts of it that are written in Mint itself. The text line editor and the backspace handler is written in Mint 😅 so right now MINT can do prog, drive and read ports etc. You can do anything that machine code can do including accessing all the TEC-1 hardware right now. This makes exploration of hardware easier, even if you end up rewriting it in machine code after prototyping in MINT. To output a byte to port one you go: 

```
> #FF 1 \O    \\#FF is hex
> #FF 
```
or
```
> 255 1 \O    \\base 10
```

The bit-bang port talks to the terminal, Craig has all the details. It seems pretty straightforward code though. Less than 200 bytes for bit banging. Even less for 6850. It requires a 4mhz crystal to be accurate. And it talks at 4800 baud. You can go faster with the chip /4800 baud as long as you got the right baud crystal i think its just a divisor. It's basically whatever Craig did on the original Southern Cross. It doesn't use interrupts so it's more limited but it's amazing that it works as well as it does. With an interrupt driven acia you can paste text into your terminal program and the TEC can receive it as fast as you can send it. With bit bang you paste with a say a 20ms delay in each character but it actually works just fine apart from that. So you can edit your program on your laptop and use cut and paste to get code sent to MINT. The delay is a terminal feature so use Tera Term 
https://ttssh2.osdn.jp/index.html.en


I think we will have a ROM ready shortly so the plan is to announce in December 2021. Sooner the better but Craig wants to get some issues fixed on his 6850 board. It has automated tests so I'm pretty confident it will work. It means I can refactor code without fear of breaking things without knowing it. It already runs in asm80 of course. You could try it out there https://github.com/monsonite/MINT . You just import the repo into asm80 and emulate the file TEC-1ROM10.z80 . Apparently the word "refactor code" was not used before the Forth community coined the term in the 1980s. It's very mathematical of course but programming with a stack is very similar to doing algebra. It's a common term in software engineering.


When you do `> 1 2 + .` you get `> 00003` . I would have preferred to drop the leading zeros. This is Ken's code. One day I'll fix it so it just shows 3 😉. No dictionary so it's just all the symbols plus many alt combinations. To count to 100 `10(.)` They at least start aligned like hex numbers do. With nearly nothing spare any improvements will have to wait. The README has the whole language in a table. You declare a definition but can only use 26 upper case letters. `:A `hello World`;` . Think of it like a zx81 basic but in 2k instead of 8k, and faster!. More like a Jupiter Ace but 2k, Did I mention it was 2k 😅, I think you will have an easier time reading and understand this code, It's way simpler to read (and frankly develop and debug) than Firth.If you define a few definitions you can list them by pressing crtl-L. You can edit an old definition with ctrl-E, It will ask you which letter to edit, You can use all the lower case letters as variables. Many commands are accessed by a `\` . You can see the state of the stack with `ctrl-P` . Any feedback would be a big help to improve MINT. I try to keep the README up to date. The documentation might lag a bit but it's pretty good. Just allow some time to get it. The great thing is that you have these variables a..z to use so you don't need to do as much stack juggling as Forth. A secret (less documented) is that you actually have \a..\z to use as well so that's 52 variables! I used a symbol to mark a character following `:A .... ;` or `
:<char>.....;` . You can run the definition by using `\G`. `?A\G` would do the same thing as simply `A` . Yeah I think the wording needs correction. I use the word opcode but there are user defined definitions and built in operations. They are both a single character. We call them operations, getting the language right is certainly an issue. There's a lot that will be familiar but the syntax is new. also `"`, means duplicate the top of the stack. Why? Because there are two ticks side by side. In Forth that's DUP. like this `'`, means drop the top of the stack. Why because it's a single tick by itself. That's DROP in Forth. Yeah most are ok once you've learned them. They make sense like `& | ^ ~ \\` for AND OR XOR INVERT. There is a weird one that I will blame Ken for 😂 the `{` it means shift left and `}` means shift right. You get used to it. Most things are learned quickly. `(....)` is a loop. You put a number at the start. But a loop that goes only once it's like an IF THEN. So if the number is 0 that's considered false and the (...) Won't run. If it's 1 it's considered true and runs once. Read the documentation I linked to earlier https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md The README is a very brief summary the documentation is like 9 chapters so far, like a tutorial. I think it's good, Ken did all the work. I just think it only scratches the surface of what you can do with MINT, so we are working on much deeper examples than the see here. 


Is it bug free? I think so, but it's not very tolerant of user errors right now so it can crash. For example you can crash it with a `;` if there's not a matching `:` . Catching errors takes space so not needed if you know what your doing. But I don't think there are actual bugs. That's what my tests are for. Maybe a editor call "Lint" (rhymes with MINT). Best to write most utilities in MINT not redo MINT source. You will see a file there called test.z80,  it has a lot of tests. You can learn MINT by looking at it BUT unfortunately the assembler forces me to write `\ as \\` .  So you need to remove the second `\` before typing the code onto the MINT command line. So you can do an array of 16 bit values by simply typing `[ 1 2 3 ]` , MINT will allocate the array and return a pointer to it on the stack and the length. You can declare a byte array by doing `\[ 1 2 3 ]` and it returns the address and length in bytes. That's pretty powerful for a simple language. I want to do strings as well but ran out of room. Next version. But you can print strings of text by typing ``hello``, That's the back-tick ` not '. 


### Crag Jones
"My job is getting it to run on the TEC/SC so I have to learn how to program it myself, I'm not a Forth guy either so it's going to be a steep learning curve! I think Ken and John have squeezed a lot into the 2k space of the original TEC ROM. Yes, It only runs through a serial port. The whole idea is to get it to run on an old TEC-1, 2k ROM 2k RAM. Of course you need to add a serial port to the original TEC, it will support either bit bang like the SC or 6850 ACIA. Your tec-APUS board would be perfect with the maths chip and MINT can then do higher maths, it's all part of the fun!😂😉 We will have to do a mod on the TEC board to gain some IO, I will talk to CH and get his thoughts. I am about a day away from trying the APU, so don't get too excited about another rev until we get it fully working!



###  Back to John...

Maths question about `/`
```
56000 44 / .
00032
.
01272
```
What is the 32? I'm not sure if it's documented well but it's the remainder, 56000 modulo 44. So the `/` is really `/ mod` and it returns two values. If you just want the whole number division you drop the modulus part. `56000 44 /` If you want just the modulus you swap the results and drop the division part `56000 44 / $`  This means that every division is basically a fraction `56000 / 44 = 1272 32/44` . There is no floating point arithmetic but no loss of accuracy either, apart from 16 bit accuracy.


Chris is still working on the low level routines and hasn't merged them back to the main repo yet. I think the place to look right now is https://github.com/crsjones/MINT where there is working code for the TEC-1F. You'll need a bit banged serial connected to the TEC-1D, you can probably then run Chris's serial monitor. Once that is going MINT should drop in just fine. We will be making a release shortly with everything in one place. 


We have put a fork of MINT and the MINT documentation into the tec1-group. This maybe the place where all the tec1 specifics will be made available in the next few days 
- https://github.com/tec1group/MINT 
- https://github.com/tec1group/MINT-Documentation. 
- You can see an example of creating a counter on the tec1 displays here 
- https://github.com/tec1group/MINT-Documentation/blob/main/counter.md


Speed; we measured some rough speeds, MINT is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see, so for a 4 mhz clock is that like 400 kHz clock, we need to come up with more representative programs in native and MINT to get a fair comparison, right now we are just doing raw loops with nothing in them. On a 4Mhz Z80 run MINT, it would be a 10th less of the speed of native, that's a guess, so that means it would act like a native z80 running at 400 KHz. Given that the original tec-1 ran at like 100 Khz and Mon-1 expects that to do music, I think we have enough speed. I was worried about this for a while but it seems pretty good. I need to give it more realistic benchmarks though, ones with calculations before I make too many claims. Take a look at this example because it uses a number of MINT concepts, you can use the documentation 

- https://github.com/tec1group/MINT-documentation/blob/main/counter.md 
- https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md
 

BASIC; I don't know why this was the only option back in the 1980s, There was one Forth based Sinclair clone but not much else. These days it's all MicroPython but thats slow also on small machines, maybe the change was so radical, Forth can look off world to the lazy eye. So it may have fallen between machine code and high level language. The target for MINT is for machine code programmers who want to prototype quickly. The interactivity and no assembler or compiler is the main selling point. But you still need to understand bits, bytes, memory and ports. The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. Also I thought MINT is easier to use than Forth. Anything you learn in MINT can be applied to Forth however the best thing is there are lots of global variables available so you can get away with less stack juggling. You can take the regular Forth and write the MINT equivalent. Using variables is easier while learning and trying things out. The system is still limited though, keep in mind it's a 2K language, but we can explore how to work with those limitations and to expand and improve them. Tiny basic, the smallest basic is still 4k, add more RAM and you can write more code. It uses a heap, so you don't always have the use the variables. You can create arrays of any length in memory. Yeah a big part of introducing MINT to the TEC-1 group should be the explain how the ROM works.


Trampoline; That's a definite speed feature I learned from Australian Forther; Peter Jakacki. It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double. But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page, hence the "trampoline" which is Ken's term he learned from the Gigatron guys. So you put your primitives in that first page and jump out for the longer routines. A byte gives you one in 256 bytes to jump to. You can put a routine right there or a jump. Short really common routines are inlined in the 256 bytes but you can't fit everything in there. So all the classics are there like dup, drop, swap etc.


Classic toggle a LED, what would the MINT code look like ? 
```
1 2\O 0 2\O  \\in ver 1.0
```
Also a flashing LED might needs a delay so maybe add `1000()`. The `2\I` reads the port and puts the result in the stack. `\I` and `\O` are examples of `\` commands, that's how I expanded the vocabulary from tiny languages like STABLE and made it more capable like Forth. So retrospectively we should revisit all past Talking Electronics ASM code examples to MINT. Also BASIC, C, Fortran, regular Forth and more is not off limits.


Advanced examples; I implemented map, reduce and filter over arrays. There is a lot of power in arrays. Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md . It shows how you can do a bunch of different actions with little code. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. So MINT is not meant to be advanced. Ee can improve it to make it more useful. I think Craig is enjoying playing with it with his hardware, so I think it may work out good for a few people who like to make things. I'm not expecting it to be a good success outside of say three or four people in the group. Anyway I'd say your interest in Forth on the TEC-1 was a big part of the reason why MINT exists. We have do some outstanding project to put it in. We have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it. It's a lot easier for people to make hardware than to write software. There are some exceptions like Brian but most are hardware first people. Also you can embed MINT in your machine code very easily too. eg,
```
CALL enter
.cstr "Hello World"
JP (IY)
```
So you need MINT to be in memory but then you can have your own code in ROM too, so you can call MINT from ASM, as well as call ASM from MINT, `zzzz prints zzzz` in MINT. Yes to call ASM from MINT. You could load some code in an array `\[ #c3 00 00 c9 ] \X` . That's just one way but `\X` executes machine code. Then RET returns you to MINT, So you will find some MINT code inside the ROM. I handled a few things like printing the stack and driving the backspace key using MINT code to list the words or something Ctrl-L lists the words.  You use `?` To get the address of a definition.
```
:A 100 .;
```
- `?` A gets you the address of this definition
- `?A \G`  would run the MINT code at this address
- `\G` executes MINT code
- `\X` executes machine code


There's a lot there and the documentation is still a bit basic. Check the README for a brief explanation of all the commands. But it's only 2K so you'll learn a lot just from reading the source. CJ is doing serious work, his really good for hardware. Yeah I think he's digging it 😄 I think Craig wants to do the 7 segments first because it's very TEC-1. See video of it working. The TEC-1 MINT ROM code is already up on the tec1group/MINT repo. I'm writing another tutorial in addition to this one, a bit more problem oriented. Also Brian has shown the most interest apart from you. I'm going to put together more TEC-1 specific examples. Check out the Mint-cookbook repo. Only one example in it so far but it will grow over the coming days. Also check out the tutorial I'm writing there; https://github.com/tec1group/MINT-cookbook/blob/main/mint-tutorial.md. It's slightly different from the text Ken wrote. 


I pushed a quick fix into the repo so you should have a more stable version now. The issue was just with `^P` (ie control-p). Just pull again from github into asm80 to get the latest. Under flowing the stack is going to cause issues with the print stack routine. I'll have to see what I can do. The problem with underflows is that the depth of the stack becomes negative. Print Stack is supposed to detect negative numbers but it's not working too well at the moment obviously. If you treat a negative number as a positive one accidentally it's going to be a really big positive number. eg `-1 is $FFFF`. 

OK I think I finally fixed the if...then...else mechanism which was also breaking ctrl P. Even if you underflow the stack it should still keep working (printing just => for a negative stack depth). So pull from https://github.com/monsonite/MINT into asm80 and continue to experiment. As long as its the latest code, ctrl-P should work. Please let me know if you cant get it to work. Also keep trying to crash the command line. It is valuable info especially if you know the steps that led to the crash. This will help me improve the robustness. Unfortunately crashes ruin the interactive experience so I'm trying to reduce the most common cases. The piece of code I was trying to get working is `\()()` , this is the IF THEN ELSE mechanism of MINT. You put a condition of TRUE (1) or FALSE (0) in front of `\(` then you put the "then" clause and close with `)` then else clause then follows between `(` and `)`. For example: `2 3 < \(`true`)(`false`)` gives  `> true`. The problem I was having was that it wasn't nesting inside loops and I was using that to drive the code behind ctrl-P . Anyway it seems to be working now. Please keep the bug reports coming they are really helpful. also Facebook mangles MINT code but you can preserve code in messenger by starting with three ticks (lowercase tilde key) on a line by itself and ending with another set of three ticks on a line by itself. Ignore the brackets, as .md does not like 3 ticks as a tick example.


MINT.asm line 1257 looks like this, why?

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


`\D` pushed the depth of the stack on the stack
```
\D
1 2 3 \D
.
..... \D .
```
but you did ....... first. I agree its the wrong answer. I was expecting a higher number so my test is failing, needs work. Indeed, I have a few ideas, the \D should be returning a bigger negative number. I'll look into it, this has been a really interesting challenge, also the size constraint has been very tricky. I'm really pleased with what i managed to squeeze in. it's fairly decent. It's got arrays. but every modification usually involves shifting routines around to fit, it's better than basic! `\D.`, `65532` is the correct answer above (-1). MINT doesn't automatically format numbers as signed so numbers about 32000 are actually negative numbers. I'll think more about this. when `\D` goes into negative territory, it's basically an error state for the command line. I think it should be reset to 0 in that case. When running a MINT program though I won't check it, just make sure they match.  Chuck Moore got around this in his later Forths by making his stacks circular, so it didn't matter if pushes and pops were matched. But I don't think its too hard to match them in code. It's a sub-optimum solution 😉 "known behaviour". Like typing too long on a line, I think this is a bug from the interactive use perspective. So I'll fix it. i only did 3 ... not deep. it's potentially a pretty serious issue, anything that pops above the stack is not good. `\D` is but you shouldn't have this issue. I'll reset the stack pointer to 0 if it goes negative while in interactive mode. The data stack grows down like the return stack. Pop too many data items and then push some and it starts to write into the RAM of the return stack (!) fortunately the return stack is pretty large so I don't think that's a big issue but you can see that interactive mode pushing and popping needs to be made more robust.
I put in an extra check to deal with popping the stack on the command line. If the stack pointer goes below the start of the stack it resets it to the start. It won't stop everything you might manage to do within a single line of text but it will do a better job of keeping MINT on the rails. 


Some people think MINT is harder than assembly but I actually hard thing took years to learn and then finds simpler thing harder because its unfamiliar. It's the difference between "easy" and "simple". Easy is the thing you already know. Simple is the thing with less complexity. So we get to irreducible complexity, simple can sometime be hard. I'm a big fan of simple, it's harder to reduce complexity than it is to increase it. Learning new concepts is harder but the end result can lead to greater simplicity. It's like mathematics where someone talks about the elegant simplicity of an unfamiliar concept. It takes work to get to simple. 250 old nerds; 50 year old teenagers 😉😆😆. its why I still have to choose my words carefully when I talk about TE, they are deeply conservative. Frankly only a few are creative that have taken to MINT, less than a handful have to crank out some project to draw the rest in. We need more documented input, lots of projects, lots of repetition! It will get there but it needs perseverance. I want to go bigger with MINT than this group but it needs a lot of work no matter what. My advice is to forget other languages and think about it like assembly for an imaginary 16 bit cpu. 


Use lots of definitions and keep them short, like 30-40 chars long, each definition should only do one simple thing, it will be made up of groups of commands, use spaces to separate them when it makes sense. Use variables rather than a lot of stack juggling, you have a..z and \a..\z, don't pass too many arguments in a definition, just 1 or 2, maximum 3. This is not C.  So this is kind of like the advice that Chuck Moore gives. The beauty of MINT and Forth is that composition, in the mathematical algebraic sense is easier than with other languages. You can make these short reusable pieces, test them thoroughly and then just join them together like legos. I think it's extremely powerful. 


The emulator will be in sync with the MINT engine. it prints slowly though, so I/O is much slower than on real hardware. MINT without serial i/O is very fast, so great for hardware. By the way anything you learn in MINT will help with Forth, although now I'm more interested in MINT than Forth 😉😉 I'll be presenting MINT to the Forth2020 group in February with ken and Craig if he can stay up that late. It's tough. It's been a great collaboration but they let me take over in the areas I wanted to take over. Craig's bit bang routines made it possible for the TEC-1. Eventually I hope to get USB working on my original TEC-1, but I still have some work to do on that. Hardware is not my strong suit these days 😉.


I fixed that ctrl-P issue now I think. There's `~128` slots on the stack. If you overload it you'll overwrite the ROM; that's not an issue for real hardware but maybe one for asm80 emulation. No normal MINT program will use anything more than a two dozen slots. The input buffer is 256 characters long. I don't currently have a limit check on that so don't go too long, it might overwrite memory. I'll see what I can do to fix that. I think you are popping more than you are pushing. I think I might be able to put in some protection against that when in interactive mode. I don't check while running the program if you have popped too many, a check like that would slow things down, but in interactive mode I might check for a negative stack pointer and set it back to zero, the tally of pop/push does it matter? So long as stack is cleared. It's an interesting issue because people are going to do this. They don't know the state of the stack pointer. So how to manage the sp status? It's a literal stack pointer so if you pop a lot then it could go below its starting state. It could be fixed with more pushes but I think it needs to be fixed for command lines use. 

Always assume that a command will eat its arguments. After doing `><` or `=` the original parameters are removed from the stack, this is normal. Every operation consumes its arguments. If you want to preserve the two values you should copy them, to copy one argument, you duplicate it with `"`. To copy two arguments is tricky but easy to do with `%%` `%` means OVER ( a b -- a b a ), `%%` means ( a b -- a b a b ). So use `%%` before `< >` or `=` if you want to keep the values for a later calculation. 


Division;
```
10 5 /                                                                        
=> 00002 00000                                                                


5 10 /                                                                      
=> 00000 00005                                                               
``` 
Is this correct? How many times does 10 go into 5? 0. What is the remainder of the division 5/10? 5 (it's the numerator), if it goes in 0 then 10 is still left over?  Wrong, It's a modulus of 10. It's the top part of the fraction.

``` 
15 10 / 
=> 1 5
``` 
See 5/10 is 0 with 5 left over. 10/10 is 1 with 0 left over. so "left over" is not the implied meaning, its modulus used. Confusing. Modulus is the remainder. This is integer division, you end up with fractions. 5/10 gives you zero but you know there's more than zero. You can't express it as an integer but you can express it as a fraction. You know the denominator already (it's 10). The remainder or modulus is the numerator. The answer is X whole numbers Y modulus. `X Y/10`. In this case that's `O 5/10` . Obviously 5/10 can be rationalised further to 1/2. That's the complexity of not having floating point. But you get very good precision for rational numbers. 1/3 instead of 0.33333333333 etc. Irrational numbers like Pi have to be approximated by fractions, so we lose precision, no rational for pi, 355/113 is a reasonable approximation. With bigger numbers on numerator and denominator you can get a higher and higher degree of accuracy. Ultimately floating point is just a hack like this. Everything is an integer in computing. The Z80 doesn't have a co-processor, unlike modern CPUs. You can implement floats in MINT but it's more work. The alternative to ratios is fixed point arithmetic. The results need to be scaled. Floating point can also be done. Floating point is an integer part (mantissa) representing a number starting with 0.xxxxxxxx and an exponent part representing a power of 10 (or 2). It's the equivalent of scientific notation for large numbers. To add two floating point numbers you have to scale them so they both have the same exponent and then add the mantissas. eg to add 0.123x10^9 to 0.1111x10^10 you have to scale the first one to 0.0123x10^10 then add them => 0.1234x10^10. This comes up in Forth discussions as well. In Forth there is usually a third stack just to handle floating point numbers. 


Big numbers; when it exceeds the limit it rolls over to 0 again and again, is there a way to count the number of times it rolls over? In z80 you have the carry flag. MINT sorry no. I think you need to detect for zero after an increment. So yeah carry or overflow would be good to handle but there's no mechanism in MINT. Only something like, `a@ 1+ a! a@0=(b@ 1+ b!)` . Where b only gets incremented when a wraps around to zero. Would a small code change to trip the flag be possible in MINT? I'll have to think about it. It's an error condition caused by any numeric routine. But for a simple increment of one, just checking for zero should be enough. 


What is the central source? is it still orgMINT ? Yes, Get everything from orgMINT, That is the source now. Don't use anything from monsonite or TEC1 group.

When using `\X` how do you recover back to MINT? I will have to check but you should be able to use opcode RET to get back to MINT. But I changed the syntax in the latest MINT. `\X` is deprecated, there's another way. `\A` to `\Z` are not used any more. Been like that for a few months. I need to see what documentation I need to change. So for example `\O` is now `\>`. I just think you need to make sure you are using the latest. It's been stable for a few months. I haven't changed it (need to get back to it again). Keep me informed of your progress and problems. I'll try to fix them if they are bugs or wrong documentation. In ver 1.1 you have `\#0` execute machine code at address. I want to execute from array etc `[ff ff c9]`. You could do it. Make it a byte array ie `> \ [ ff ff c9 ]` . This returns an address and a length. Drop the length and execute `> \ [ FF FF c9 ] ' \#0`.


How to read the value of Z80 registers? MINT is an interpreter so the registers are being used in various ways. So they will keep changing unless you are very careful. You can execute machine code though. You can push the value on to the stack but you need to do it with care. Have you tried to run some machine code in a byte array yet? You can push a register pair's value on to the stack and read it from MINT later. But I'll explain the details after you tell me what you are trying to do and what you've attempted so far. It might help if we do a video chat in the evening. I haven't been doing much coding lately but I'd be happy to help get you over some hurdles. If MINT needs some tweaking this would be a good opportunity to do it. Can be any evening. 


Many versions of MINT, which is right version for 2k ROM tec1d with bitbang? The other day my question about registers was to to do with a program that was calculating square roots, I wanted to call that program but not my muck up the internal registers of MINT but I haven’t quite worked it out yet because the code is not mine it’s off the Internet and it’s still a learning process for me but I thought it was rather interesting. Ask Craig Jones but bitbang is turned on by changing the value of a constant in the constants file. I haven't got it in front of me at the moment but it's fairly straightforward. I would suggest you create a small routine which does very little. For example adding two 16 bit numbers and pushing the result in the stack. Then it will be a simple case of swapping the adding code for something more complex. Leave it with me and I'll create an example of this as a starter, then we can take your routine and set the registers as appropriate. I'll let you know when the example is complete. Really appreciate your perseverance Stephen. Let's work together to solve this issue. The reason why I need to be involved is that there are tricks with the stack involved which I just need to work out so your routine can work from MINT. 


Why do some folders import into asm80 and some don't, is it to do with path depth, or a permission thing? As far as I understand ASM80 imports folders but turns them into files which is useless. I think it's better to just import repos that don't have any folders in them. I don't use folders in MINT, just keeping everything flat. I haven't run MINT on TEC-1 hardware yet. Only ASM80 using the 6850 emulation. Craig has run it using a TEC-1 with bit-banged serial. 


Have you stopped MINT development for now? Yes for now. So it's stable. If you send illegal input or anything else, it should have caused a NOP so I'm not sure about the hang. The system should be robust against this sort of thing. So consider that a bug. Ctrl-d should do nothing. Finding bugs is useful for testing but I'm embarrassed that I put the bugs in in the first place 😂. The tricky part is the 2K means that any code change requires code shuffling to make it fit. Its very very tight. Cramming for maths stuff like logs, roots, sine etc is out of the question and more string manipulation. I think an additional 2k would be needed to add real mathematical routines to MINT. You can do anything with more ROM but 2k is a landmark! Tiny BASIC does less and requires 4K. MINT is way better! With more ROM I would use it to implement Forth. MINT is a bit simple and harder to read. But I think it would be possible to make a more friendly language which was still tiny. Unfortunately the Talking Electronics stuff was never intended to be so limited. I'm more interested in innovation and so is Craig. I couldn't care less if JMON does or does not work. Its a curse.


Question; `? \< 80` this would take input from a port, is `\<` enough? or is `80 \<`?  And the `?` is input from keyboard only? I made this changes in version 1.1, But yes `?` Gets input from keyboard `\<` reads from input port. these `\<` and `\>` are on and off the stack then. So xdata and xport as in `\>` outputs xdata to xport, xport `\<` reads from xport and places the data on the stack. Everything uses the stack. There is a lot of explanation missing in the chapters. 


Ken Boak has lost interest in it particularly the newer stuff I added. He mainly wrote about the arithmetic stuff which is fairly straightforward. Anything starting with `\` is kind of "new" and not really covered by his documentation. That's why I started the cookbook but it's incomplete as well.
I can add you as a contributor to the orgMINT repos. You are in the best position at the moment because you are trying to piece it together and get it to make sense. I'm both too close and (lately) not close enough. All of us are motivated by interest. I haven't done that much in MINT because interest in it has been low. I think that a language like this is better than machine code and could go somewhere. I'm keener if you are. As I move learn I will make projects with it, and pull in small ASM fragments as well. Excellent. Yeah I would like to assist. It makes a more polished product if we can fix the problems as they get found. Yeah integrating fragments of z80 is a very valuable feature of the language. 😄 it would be good. I know Craig would like to take it further. As you know Craig is a really talented. I spent an afternoon with him at his place a while ago. A really top bloke. The group has talent too, but like you said it depends in interest levels. Craig has taken my tec-APUS miles ahead, he is smart. 

Example of `\_` ;
```
> :A 10 5 > ( 4"*.);                                                         
A 
00016                                                                         
ctrl l  
=>                                                                          
>  
A 10 5 > ( 4"*.);
```
`\_` may be experimental. The idea is to use it to terminate the execution of a loop. I think it terminates the command you are in even if it's from inside a deeply nested structure. Its conditional so it terminates if the top of stack contains true. 


`^H` is literally backspace in ASCII, takes no extra code space. Duplicated functions probably aren't wasting space, just both pointing to the same code. 
The syntax `^` and ctrl are not the same. `^H` is a convention meaning control H... I agree that's confusing. I'll avoid using that in the documentation. 
Also `\` already has a special meaning in markdown like in this document. 


Speed; Yes it's about an order of magnitude slower. 4M Hz to 400k Hz, which is ok for an interpreter but eventually it needs a compiler. Yes compiler.  Forth inc do that and any code not used gets stripped. Its still fast enough to scan displays but yes it would be possible to expand the code into machine code. It will generally be larger but each instruction would be faster. MINT is small but each instruction runs 10 times slower due to the overhead of the interpreter. Mixing MINT with machine code is desirable for performance critical sections. 

Arrays `[ ]`, I make an array and cant see it with ctrl-p. Ok they are integer arrays. You probably want byte arrays `\[ ]` such as `\[ 1 2 3 4]` . When you create an array you get it's address and length ie `3378 00004`. Ctrl-p won't work, it's not on the stack, just the pointer and length, so I can do a  `@3378` or `[ 1 2 3 ] ' @ .` That's from memory, I haven't tested it but something like that should work. The ' is drop, we want to get rid of the length, so drop fetch display. Drop to get at the pointer. 

Does `@` need a suffix value? `@` is FETCH a value from memory, It just reads the integer value at the address. so `20(@.)` dumps 20 locations. `20(\i @.)`. I did 200(@.) and it crashed. Not sure why it would crash but consider that a bug. The `\i` loop counter variable needs to be added to a pointer to be useful. I have some on my tests. So `\i` is a pointer to a variable in the loop, see them at https://github.com/orgMINT/MINT/blob/main/test.FAST.z80 . Yes I think this one is the most basic. So you got the test then the answer. Note that \\ means \ because of the assembler. So you have a lot of examples here. I used `$22` to represent the ASCII for the tick symbol, cannot write it into this document as its a .md thing. Again because it's the assembler. So `$22` means drop. You would think ASCII is displayed or interpreted the same. Nope. Its the way that the assembler handles strings which is not sophisticated. My tests are MINT code stored as assembler strings. `$22` only used once. 

db ? db is assembler for define byte. then ds? Define space. You tell it how much space to leave. Cstr defines a C string with a 0 at the end. A null terminated string. You didn't use ds. No but you'll see it in other files. Like ram.z80. ram.asm ? I use it to declare space for stacks and things. 
Yes correct. I only use z80 extensions on files I want to run. You'll learn some neat things in here 😄. But you call in any extension into a running .z80 . Some are straight from Forth. Yes correct. I found this as convenient when I accidentally run an include file, it creates a mess of unneeded files to clean up. Its brilliant. There's nothing else as good. So you have the main.z80 and everything needed is called in, whats not gets left out at compile time. Yes that's right. And the tests all run too so they have a z80 extension. I am very keen on the tests, they keep proving that the code works. I could never interest ken in learning about testing. But they are essential in any assembly project. Ita a quick way to test after every modification to make sure nothing is broken.  Yes it is the way a complex system like this can be kept going. They aren't perfect or cover every case. 


Labels; `a.....z` and `\a....\z` is an extra 26. Yes. but some are already reserved, ie `\a \b \c \d \h \i \j` . Correct, the rest are available to use in your code.  Can you make more like `\\a.....\\z` No you cant. So `\a` is just like a just extra same for `\A....\Z` extra. Yes. `\A ... \Z` are currently unused in MINT. 

Why did you make `\#1 \#2 \#3` etc, like `\#4` is same as `ctrl-p`. It was only for low level operations. The `\#4` is used by `ctrl-p`, so code can call it but not human keyboard. So I see the `\#` numbers like operating system calls. Low level, speciality use only. I wanted to free up `\A...\Z` but I don't have any uses in mind. Why not use double letters, `AA AB AC... BA BB BC` etc, or that breaks the quick ASCII scan? Its a good question, an option for later. I think the language could be made much more readable like that I just haven't decided on the direction yet. 


Yes you'll see some examples in test.FAST.z80 . They are certainly the trickiest to understand. `\@` how to use it? Its a byte fetch. Is it a hex address fetch from mem location, or a label? Fetch an 8 bit value, `\@ 0cff`. Whereas `@` will fetch a 16 bit value. If you use `\@` it will only return the lower byte. What value do you write after `@` ? You don't write anything after `@`. The notes say `-- val`, so is `--` is a value? No, `--` means "becomes" ? like `a b c -- b c a`. How would I use `@` ? Like this `1000 @` returns the 16 bit value at 1000. 1000 is Decimal by defaults, or use `#0800 @`. `#0800 \@` returns the byte at #0800, these are all the same memory spaces, you can treat them the same. But in variables you don't care where they are in memory, MINT takes care of that. 

question; `! a`; how do I know where it is? Do you need to know where the variables are stored? Maybe create a new ctrl-something to display the values stored in `a...z`. Yes good idea. Look in ram.asm to see the layout. You could write a routine to do it. I didn't add it for no good reason I can remember. There is no code in ram.asm for space holders. Yes. You can't fill RAM from the assembler. The assembler writes to a ROM. You can't concatenate RAM into ROM. It can't define data in RAM but it can decide where things will get read and written. This is the memory real estate. 

How to read a character from input; is input a port or kb, etc? It will wait for the keyboard or serial I mean, and put the character on the stack. Right now? MINT is connected to the getchar routine written in the lower $100 of ROM. If you need getchar linked to another port you can customise MINT. The current approach is the simplest one possible so it can be made more sophisticated. MINT can be adapted. You probably need to talk to Craig about this detail. 

Idea, propose free up ctr-p for something else and ctr-l for listing all things in one hit, eg 
```
\\ current
ctr-l
>
=> 00002 00003 00004


\\ new                 
:A $ " { . ;
:B 5(A);             
4 a! 5 a! 12 z! 13 \c!

ctr-l

=> 00002 00003 00004
:A $ " { . ;
:B 5(A);
a 00004 b 00005 z 00012 \c 00013
1520   \\ memory left
```

Well that's different from the way it works. Sure I can show the stack with a listing of the definitions like that. The last line is not a definition and doesn't get stored after it's run.  It gets thrown away. In my opinion a program is only the code stored in a definition. The rest are commands used to run definitions and these are not stored. The last line I'm referring to is `4 a! 5 a! 12 z! 13 \c!` . I consider this a immediately executed definition. You can run a program by executing commands with A, B etc. If you want to add command code to your program, put it in a definitions. There are immediately executed things and stored for later things. Definitions do not immediately execute they just get stored. Everything else is immediately executed. The immediate stuff is not part of the program. A program is a list of stored definitions. When you do this `100 a !` you are not adding to the program listing you are just updating a variable. If you do this `:M 100 a !;` you are adding something to your program. To run it you have to execute the command M. The idea to get a group listing with ctr-l is a design decision. You can't list these immediately executed command because they aren't stored anywhere after they are run. When you type a line of text in it gets stored in a buffer. It then is executed and the buffer is reused. If while executing this buffer it reads a `:` it knows that it's a definition. It reads the next letter let's say it's A , it remembers this and copies the rest of the definition to somewhere in memory . It stops copying when it sees `;` now you have a definition stored for A which you can run later. The buffer is then reused. So `:` is a command but it's effect is to store something and not run it. So I consider a group of stored definitions to be a program and control-L lists these stored definitions. There's nothing permanent stored in the input buffer, it's always being overwritten. What you are thinking about is keeping a history of past executed lines. This would be possible (think of how you can bring back lines from the Windows command prompt) but I haven't implemented this. I thought it would consume your limited memory too quickly. It could be done but I think stored definitions are the things you need to store, not transient commands. 


I tried;
```
:A 2 1 > a(x);
4 a!
A
```
got alot of xxxxxx's maybe bug? I wanted to loop and print 4 of x, ie xxxx. Its Not a bug `:A 2 1 > a@ (x);`. You wanted to loop the value in `a` instead you looped the 16 bit address of `a`. It takes a little getting used to. It's the same as Forth. I thought `a@` would have dropped the value on the stack and that value is used as loop counter, why did the address of `a` get used?. So what is the right way to write it ? I tried `:A 2 1 > a@.(x);` got `00004 x` . When I press ctrl-J I cant edit the line other than back space, also if I have more than one command it only edits the last one, eg `:A...;` and `:B,,,,;` . it edits B not a choice. I fixed it lol, `:A 2 1 > a@"(z);`. The only way to edit is backspace. this works now....
```
\\reset
MINT V1.1                                
> :A a@(z);
2 a!                                   
> A                                      
zz                                                                              
```
I thought it would loop the memory address times. `a@.` Will print 2. So it's like `2(z)` then `a.` Will print a memory address.
then `a@` pushes 2 on the stack, `a` pushes the address of `a` on the stack. 


Edit stuff with control keys; 
```
Symbol	Description
^B	toggle base decimal/hexadecimal
^E	edit a definition
^H	backspace
^J	re-edit
^L	list definitions
^P	print stack
```


Use control-E is asking for input, I press ctrl-E then get ? then I add `A` enter and brings it up, great, nice! Yes you need that 😅. I feel that the language has a lot of challenges that could be fixed with better syntax, Things like a should just return its value, you don't need it's address most of the time. Stack manipulation could also be simplified, But these are just high level thoughts at this stage. Variables are usually easier to use than the stack. Try to keep the number of items you use on the stack to a maximum of 2 or 3. Use variables to store temporary ones. 

 
https://github.com/orgMINT/MINT-cookbook/tree/main/02-6-digit-light-chaser;  What is the `#40|` used for? To ensure that bit 6 of the selector byte is high, 40 hex keeps bit 6 high. Bit 6 is used by Craig's bit bang interface so that's just to stop noise going out on the serial line. So it logically OR's 20 and 40 to lock bit 6. ie `#20 #40|` gives 0060 . Any value ORed with #40 will set bit 6 high. Masking with AND and now OR `|` has a whole new meaning. So the range is `1 2 4 8 10 20 40 80 100 200 ...` Yes OR is kind of the opposite process to AND masking, it sets things to 1 as opposed to resetting things to 0.

 
This is weird 
```
:A B |
:B a@B@;                                                                      
:C ??;                                                                        
A                                                                             

MINT V1.1 \\it reset by itself                                                                      
                                                                               
?                                                                             
?                                                                             
?                                                                             
```
I was tying to take input to feed into a b but didnt type it right then executed C and it reset MINT. Am i using `?` correctly?


New question, I typed;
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
What are extra numbers on the stack for? Am just reading input with ? the ctr-L, in the stack is extra number. Do you mean `? 12`? It will take input and then push 12. If you hit enter then you'll get `13 12`. Its on the stack because carriage return is 13 in ASCII. So you made an assumption error. What is the proper intended use of `?` then? I want the program to ask for input. To take a key press and put it on the stack, Yes, You send `: A ? a! a@ .;`. I tried it and it terminated at one input. aka.
```
:A ? a! a@ .;                                                                 
A                                                                             
00050                                                                           
```
Yes it just collects a single key press, just one key. You need to write a routine to read a string of keys. `:A ? .;` , this displays the ASCII code for the key you press? Yes correct. See the ASCII table. So you know 49 is the ASCII for `1`. If you had used `,` instead of `.` You would see it in hex
`1 is #31`, `2 is #32`. I suppose a more intelligent `?` could have read a string into the buffer and returned a pointer to the start of it and a length.


How to increment and display them all? The easiest way I can think of is to store a pointer to the buffer and loop around getting each character and writing it to the pointer. Incrementing the pointer and looping again. It should stop when it sees a delimiter like carriage return but it might be able to detect any specific character (like space). This might be an argument for having a nicer primitive, MINT is still a tricky language. A bit easier than machine code but still harder than a higher level language


`:A \c ?` increment `\c ` or \~`; `\h` in there somewhere. Hmm `\c` might be useful. I think it might only point to the start of the buffer. Can't remember. Nothing stopping you now. But I hope you also use high level languages. These low level ones are heavy going. JavaScript and Python are good to learn. python have tried not much progress.


How to increment say a or b in MINT? `a@ 1+ a!`. Thats simple, and inc a loop? put this `( )` around it, ie `:A a@1+a!;`  `A(,,,,,,)`. How many times are you looping? Because that's what you put at the start of the (). If you don't know then you need an infinite loop which breaks. And you put the increment code inside the loop, ie `0 a! 1000(A)` then as inc you test it to break. Yes. Using `\~`. ok ill try, btw I just tried `90000() vs 300(300())` and the second ones slower. Yes a bit I guess. How much slower. `2 1 > \~`. twice as slow. Nesting is bad ? Right that figures. Yes because each loop has overhead. The first example is running as fast as possible. Nothing to do. The second loop repeats the overhead of the loop 300 times. Every extra instruction in an interpreter is overhead. This is noticeable in loops. I see, flattening things out is better; unrolling. Yes but speed isn't everything. Solve the problem the simplest way first then look at how to speed it up. I did `300(300(300())) vs 27000000()` the second one is faster. 
`27000000000()` Yes. Empty loops are fast! 


When you press the hex pad on the tec1d, the 74c923 chip sends a NMI, can MINT be coded to catch this like the MINT `?` command and put it on the stack? It would be possible. Right now address `$66` doesn't do anything but it could be used to put the key in a memory location. MINT could then monitor this location to create what you are asking for. Craig has mainly decided what goes into the ROM below $100. 


Craig help me prog a ROM all good, but the tec1-group is only holding ver 1.0. and CJ said he was not even aware you are upto 1.1 with fixes. When you have time could you upload 1.1 with fixes to the tec1group. The other thing I noticed there is code for simulator and code for tec1 meaning one runs in asm80 and not on the tec. A little note on how to set it up would be be nice or its probably noted somewhere? The TEC-1 group is certainly out of date. Better to use orgMINT. I think MINT should be removed from the TEC1group. No point having multiple versions. What is the right config file settings to make it run from ROM rather than asm80. Just leave a link in tec group pointing to orgMint in case. MINT doesn't currently run on the wicked TEC-1 emulator. Not sure if that's what you mean. I invited you as a contributor to org MINT. You can't damage a version control system. That's the point of version control. I can't run the bitbang stuff in ASM80, it just doesn't have the configuration. It doesn't emulate enough of the hardware. so I cut and past it in and comment out the rest? But it works on real hardware as demonstrated by Craig. He only uses the terminal. I only use asm80 with 6850 emulation. Also Ken Boak makes it work on a rc2014. Not completely sure what he does, the only thing MINT needs is an implementation of getchar and putchar subroutines implemented on any Z80 computer. 


If you forgot what's in your array, can you relist them ? If you lose the address it's lost. It get allocated on the heap but it's a big pile of data. You could scan through the heap until you find it again but I don't keep track of the start or end of each heap item. ok. They are all around address `#0Dxx` Can I clear the heap? Yes. How? `\g@'`. The `\h` variable is the current top of heap. Reset that value to the start address so do `\h@'`. Correct. You can subtract the last thing you stored on the heap if you know how many bytes it is. This is a very simple heap system (like Forth) . Its up to you to manage it. How many heaps are there? If you make 2 arrays they will both be on the same heap. One will start after the other one. The heap stores arrays, strings, and even function definitions. So everything gives back a location and size? Yes. Well you can work out the size used yourself. Get the value in `\h@` and save it. Now allocate an array, string or command. Subtract the old saved value from the new value of `\h@`. Normally `\h` continues to increase until you run out of memory. You can reduce it yourself any time. Its just a pointer variable. 


What is the `\N`? The relational commands are used for branching and conditional execution. eg, `:T 3 < (`\N Less that 3!`);` . So is `\N` same as `\$`? crlf? Yes it looks like it got missed in the change. There should be no commands any more defined between `\A` and `\Z`. 


Why is `\(`? MINT also provides the ability to perform an IF...THEN...ELSE... constructions by using `:Y 100 > \( greater than 100 )( less than or equal to 100 );`. but `\(` hangs in ver 1.1. Hmm yes another documentation fail. I simplified it. Its now `x@(true)(false)`. If you have two sets of () then the second one is for ELSE. They need to be right next to each other, no spaces. 


Do I ask CJ to roll me a ver1.1 with bitbang? Ask him to take a look at it. It should just be a case of adding the bottom $100 to the ROM. I need to talk to him about 1.1 but it shouldn't be a big change from what he has done before. He is aware that I made some changes but I guess didn't know I had gone to version 1.1. 


`x@(`true`)(`false`)`
```
0 x!
x@(`true`)(`false`)
```
So If x contains 1 it will print "true" if it is 0 it will print "false". 


The `\i` and these `\_` `\~` how do they work? I think `\~` will just break your current loop. I came up with `\_` to solve a specific problem so don't worry about it for now. the `\b` base flag. I did a ctrl-b then `\b@.` its `00001`. ctrl-b again then `...` . That's correct. There is still some others as well, like `\i`, the slash group... `\?`, `\d`, `\(` is dangerous. At some point I'd like to take you through a code walk through. I think you'll get something out of understanding how the execution model works. It'll also help jog my memory of some choices I made. I need to clean up a bit obviously. The `\i` is useful, it gives you the counter of your current loop. eg `100(\i@.)` or `100(\i@. 10(\i@.))` . You can see that `\i` is referring to two different counters there. The inner loop has a different counter to the outer loop. But why count a loop? We have `<>=` already. `\i` is a convenience, saves you from creating another variable to count. Also you can write to it and change the number of loops. So if you kept setting it to 0 it would loop forever. Let me give you a quick internal idea of loops. Now `10()`. When you enter the loop `(` it pushes it's current address (the address of the MINT instruction pointer) on to a special stack. It also pushes the current top of data stack on the special stack. It also pushes the value of the counter variable 0 on the special stack. This stack is only used internally for tracking loops. When your instruction pointer (IP) gets to the end of the loop `)`, it looks at the value of the counter variable and compares it to the number of loops it also stored on the special stack (the limit). If the counter variable is less than the loop limit, it gets the value of the start of the stack and sets IP with it. It also increases the loop counter by one. If it's at `)` and the counter variable equals the loop limit then it pops the 3 values from the special stack and continues normally. So you can see the counter variable is built into the way the loops work but it's also available for the programmer to manipulate. Also `\i` is not really a variable, it's a function that returns the value of the current loops counter variable. So the basis of the \group is to break out counters flags etc. This is drawn heavily from Forth but the loops are slightly simpler to use. Forth has like 3 different loop types. This one is like a DO loop but you have to always count up from 0. 

So `\_` `\~` useless? I think `\~` used to be called `\B` and is useful for leaving a loop early. Why was `\j` outer loop counter variable removed? I think it will skip everything after it inside the loop so it saves you from needing to put an if statement around the rest. I agree that it might not be that useful. Its most like the break command in C loops. And `\j` was removed to save space in the ROM, no other reason. You can easily write your own J in MINT ie `:J \i 6 + ;`. Based on the description I gave earlier you can see that the address of the outer counter variable is 6 bytes (3 words) higher than the current counter variable. They are stored on a special stack (called the loop stack) which always grows down in memory. And you can see that the outer outer counter is + 12 bytes (see .lst). MINT is really just a kind of assembly language for an imaginary machine. Let's do a zoom session and we can go over the whole listing. https://youtube.com/watch?v=m66y6C54Cds&feature=share


I got ver 1.0 and 1.1 running boot from ROM with bitbang on my tec1d. Am writing a routine to do simple PWM (pulse width modulation to control a servo motor), Id like to use `?` to get a number rather than the ASCII of input, is there a quick way to input the actual number of that code, like 1 is 49, so how to shortcut it to 1, or do I have to write a routine? You'll need a routine. Numbers are #30 to #39 in ASCII , So is a single digit ok? Yes for now, rather 1-255. use `? #30 -` The subtract is so the input byte has 30 taken off leaving 1 the result thus the actual number. So if you hit 7 on the keyboard, ? Will put #37 on the stack etc. So I need to convert the ASCII code to base 10 number? Yes. Subtract the ASCII for '0' gives you the number value, `0 is 48` #30. Use hex it's easier to understand. But yes you can subtract 48 or #30. Same thing. You need to make sure the ASCII is in the range #30 to #39 as well in case the user types an invalid key. So a better routine takes more than one char. And stops at the first non number. Its a bit more work. You need a variable to store the total number, You multiply the total by 10 and add the new digit. so like this `? #30 - 10 * a!`.  

```
\\ pseudo code
Total = 0
Input '1'
Total = total * 10 + ('1'-#30)

\\ actual
a @ 10 * ? #30 - + a !
```

It needs to be in a loop. So for 255 3 loops, thus 2 5 5. I think we discussed the problem before. We could add numeric input to the language. It currently isn't a primitive. So it could be built in a MINT script. Sure, one more idea is to input as hex digits. I think it would be a good learning exercise. Its a medium level programming task. Not hard but not easy. MINT like a pocket calculator? No it's a kind of imaginary machine code. Try and cover for 0-255 or 0-FFFF. Yes break it up into several commands. Don't try to do it all in a long command. Each one can be tested separately. I will help but you'll learn a lot just trying. I'll let you try because it would be a good tutorial. And we might discover a better pattern in the process. I suggest you start with a command or is this a numeric digit? You can use this to terminate the loop if it's not numeric. Yes we need to write something more clever to solve this common task. I tried `:A `enter num 0-255` a! a@ ` you typed`;` You need `a ?` A works on the stack. So think always about the stack. Your routine uses the stack and return to the stack. `? ` Is different because it reads the keys directly but returns the value on the stack.



To save programs. The way Craig did it was to paste the text from a text editor window into terraterm (his terminal program). To make this work, there is an option to slow the pasting down to a few dozen chars per second. That way the tec-1 on bit-bang serial could keep up.


Sudo Random; this works.

```
:A 7 x@ * 3 + " x! 32555 > (`_`)(`|`);
:B 10000(A);
```
Usually it's about breaking things down into smaller and smaller pieces so you can test each piece independently. Yes loops are a real weak point. 
Putting the inner part of a loop inside a command (as you did with A) is a good practice. 


Explanation of https://www.facebook.com/ken.boak/videos/235016715376763    
Unfortunately it's in old MINT. `\E` is now `\,`, `\N` is now `\$`. He's defined each letter as a byte array. Each scan line takes a different slice. The code is not designed for readability and I've forgotten the details. See banner stuff https://github.com/monsonite/MINT-Documentation/blob/main/MINT_examples.txt . It would be good to rewrite it to show how it worked clearer. 


How to get the absolute value of a +- number in MINT considering `-` numbers are 2s compliment? So there used to be a way to detect the sign of a number but it can be worked out a number of ways. So if the number is -ve then do a negate on it. A negative number can be detected by looking at bit 15 of a 16 bit number. Negative numbers always set this bit to 1 of the MSB (most significant bit) of b15....b0, so b15=1. `#8000 & 0=0=` or `}}} }}}}` might work. These are untested. There might be smarter ways. In the number range #7FFF is the largest +ve number then one more we cross over to negative. Yes correct. Yes you can just compare values. `#7FFF>`


Good approx for sine; `x (1 - abs(x))` , Its way simpler than cordic. Right, interesting. Not sure where I've heard of that one but there are several approximation hacks around like that. Ran 200 points on x got 
![](https://github.com/SteveJustin1963/tec-MINT/blob/main/pics/sine1.png) 


Am still working on the past things, code examples, updating to 1.1, etc That's a huge help Stephen. Thanks. I've been very busy at work and haven't had much time to look into things related to MINT. The difference with 1.0 is going to be a big problem until more code is written using 1.1. Unfortunately Ken keeps linking to monsonite as the home of MINT. That's not really helping. 


Is S4, anygood ? https://github.com/CCurl/S4/blob/main/doc/reference.txt. Its written in C. Its very similar to MINT but it has C features like floating point numbers etc because C has those. It won't fit into a small space on a Z80 but it is small on systems that run C. Yes so you can imagine a small executable will still be quite large. I think Mint and S4 are very similar. It wouldn't take much to make a subset of S4 that ran on a Z80 using the Mint system. The problem with these language is that there is not much to distinguish them. Might as well do it to STABLE first. The good thing about S4 is that it's very easy to port to many different micro-controllers. If it can run C (Arduino, raspberry pi etc) then it's easy to run S4 there. I see them as languages competing for the same space. None is better. They are all poor man's Forths. I want to make a better language that is still small and fast but easier to program than these. That's a big project though. Still only at the ideas stage. Yes I think making a z80 interpreter is a really powerful thing. I want something closer to a normal language than Forth. The problem is how to make that fast without needing to make a compiler. Mint is a forth and so not very normal. Yes postfix is nice. I just want local variables. Mint at the moment has global variables, Local means you can declare a variable within your command and it only exists there. So one of the problems of traditional Forth is that it doesn't allow local variables or formal arguments. Yes performance is an important issue. This is an interpreter and arguments in forth are stack locations. Local variables in forth are stack locations, the problem is that stack juggling is hard. If you had named arguments and named local variables, truth is you don't need to do so much juggling. A circular stack has some nice features but it's not a solution. The idea is to look like Mint but be much more readable, so no dup, swap etc. Its a tough challenge so not something I will achieve in a short time. This will replace Mint, keeping reverse polish, but reducing the need to shuffle the stack by using variables. Reverse polish notation, postfix allows a simpler interpreter. I just think that the stack should be less prominent to the programmer. Am not killing Mint. Just thinking about future directions. They might go no where. Mint wasn't designed, it just came out of looking at Forth. Stable was the basic design. Yes I think we can move beyond BASIC by now. Inspiration; I'm thinking more like C or Pascal. But not with their complex grammar.
`:X { a b -> a b + } ` Where everything before the -> is an argument declaration. Still only using single letter variable names (like mathematics). This would it what it would look like. So very simple syntax but more like C in style. No complexity in the grammar. Still postfix. `:X { a b -> a b + }` 
The code declares a function X. It takes two arguments a and b . It adds them together and returns the sum. You would call it by 1 2 X. Similar to MINT but with named arguments. In Mint a and b are global variables. In this a and b only mean something while you are executing X. The variables a and b are like the first and second locations on the stack. It becomes much easier to see what you are doing by naming your arguments. Local variables become clearer too instead of shuffling, dup swap drop etc. And global variables are not safe for this because they are too easy to overwrite. Yes I think it will be a new language built from MINT. Don't let that concern you. I'm just thinking out loud at the moment. It may go nowhere. I'm not killing Mint, I just want it to be closer to the kind of language I would like to use. 

I Accidentally press the Tab Tab key when I want the key above it and then it causes the mint 1.1 to hang do you know what’s causing that?  I have seen some other weird behaviour as well where I accidentally pressed keys and it sends it again into hang state. Tab is the same as control-I. I'm not sure if there's a macro on that key. It should be possible to turn it off, Ctrl-i should be empty. So there's something else going on. I'll try to reproduce it here first. It definitely crashes. I also did this :A \\text\; then called it from memory location, it shit itself not just black screen but spilled code guts all over the screen lol. \\ is a comment. To easily save and load programs for MINT on the microbee one can connect up a PC running a Terminal Emulator via a serial link, invoke #11#00E4\! to have character output to both the screen and serial connection & invoke #10#00E2\! to have character input from the serial connection. To revert back to normal operation invoke #01#00E4\!#01#00E2\! To save a MINT program, just do a ^L listing, highlight the text and save as a text file. Loading a MINT program is the reverse. Deeron Bonnet that's brilliant. Ok so he's setting memory locations in the Microbee which reflect the input and output. This won't work on the TEC-1. But you can load and save files using a terminal program. So the issue is different. Apparently you type any control character like ctrl-W and Mint will crash. This explains ctrl-I and TAB crashing Mint. There's a bug in the EMPTY routine. The working ones still seem to work so it's just the empty one I think. I should be able to fix that, looks like this code never worked. 
Its supposed to detect a null pointer for unassigned control keys and then return to Mint. Instead it jumps off road random location. Yes. Its a simple one. The hard part is changing code with so little room left. I'll have something today. I think it should be fixed now. Check in asm80. You should be able to hit any control key combination like Ctrl -I or TAB without a crash. Looks fixed. Excellent. That was definitely a bug. Need to add a test for that to check when I change anything. It reminds me that TAB might be useful for something, like inserts a few spaces? Sure that would be simple enough. As in insert spaces to the next tab stop. Multiples of 8.


`50<` I understand but there is nothing on `\(` in any documentation, nor `<\`.  Its just ()() now, so 50<()(). Yes that's the 1.1 way, no spaces between the first () and the second (). So ()() not () (). Simplification will expose the bug. Ken wrote that code when Mint was still pretty small. There's no `else` with his `if` statements. 


When I call a number out of an array, say 3 from [ 1 2 3 4 5], does the 3 get removed from the array ? No. You are just reading from an address. If I want update the contents of the array I reference the address and index. You calculate the address of the index. So to address item 2 (the third index 0,1,2) you get the address of the array and add it to the index*2 (because these are 16 bit items), so `1000 + 3*2`. 1006 is the address of index 2. If using `\[` then *1. Yes. Its not very high level, close to doing arrays with assembly language. So to write a new number say 7 I do `7 1006 !`. I need this in tic-tac-toe. Its a good exercise for arrays, in two dimensions. You could try doing NIM. No array needed, you could even print out the matches, and take user input 1, 2 or 3, print matches as sticks `||||||||||||||||`. With Kens banner can play with other extended ascii to draw nice stuff, vt100 will render it. Yes emit can take any 8 bit number. 


I maybe found an error in Kens banner thats testing for 1 or 0. Its digging under the stack. `:C (1)(0);` or `:C "(1) 0=(0);`. I enter 1 C I get 1 but run C again on its own get 11111111111...etc. Ok so if I understand correctly it's consuming stack that might not have enough items on it. The `:C (1)(0);` is expecting a single value on the stack and `:C "(1) 0=(0);` expects two values on the stack. Ken never bothered to learn what I was doing with if...else so his code is a bit of a hack. Ok we need a simpler example. Ignore Ken's code for now, we are ignoring the second example for now. Keeping it simple, `1 C` causes a crash of 111111...etc. You shouldn't call it with nothing on the stack, because it expects one value, its an IF or a loop. Ok so if you don't have a value it will pull a random value from the -ve part of the stack. That's correct (and not what you want). Can the code be written if nothing on stack then ignore? No it would be too slow. So the problem is that Mint uses loops for ifs; this is a bad thing in my opinion but Ken decided this. Let's think about `if` as a loop. 1(`1`) prints 1, and 0(`1`) prints nothing. #FFFF(1) prints 111111111111....etc. So you must use 0 or 1 to do an IF . Anything is like a loop. #FFFF(1)(0) will also print 111111111111....Its a bad design. So your job is not the feed garbage to your `if`, it can only be 0 or 1. If you have nothing on the stack then you will get a garbage number. like using `.` When there's nothing on the stack. You'll just get what was in memory at the stack pointer. The original Forth doesn't check the stack either. Checking is just too slow. Its a good example of something that needs fixing. STABLE keeps loops and ifs separate. But it does a few other things differently. For now its good enough, Yes I think so. When Ken writes a routine like C it is one that should always be called with an argument on the stack. In stack effect notation `( a -- )`. Pass one argument, it does something. The argument on the stack is consumed. 

HI using 

```
\`
```

can I store just one character or a whole string?, eg to store the word "water", do i use 

```
\'water'
```

or do each letter separate ? like;

```
\`w\`a\`t\`e\`r
```

Just use it like printing string so 
```
\`water`
``` 

this will put a pointer to the new string into the stack. You can then print that string using 

```
\.
```

so 

```
\,
``` 

shud be 

```
\.
``` 

that means I got a typo. Does 

```
\`water`
``` 

still load the pointer and the size ? Just the pointer not the size. The size isn't needed. Mint knows where it ends.

```
\,
``` 

is for single ASCII characters like 65 \,

```
\. 
```
it prints a null terminated string. That means a sequence of chars ending with ascii 0, Basically a C language string, so string+null is printed. Its very handy because it can be as long as you like without needing a length. But to calculate the length requires some work. If I had designed MINT from the beginning 

```
``
```

would have been the default string syntax, not printing string, 

```
\`hello`\.
```

does the same thing as hello
Except that you need to free the string memory later. The \h variable is the top of allocated memory. Look at this value first with 

```
\h @ .
```

Now create a string 

```
\`hello`
```

And store that pointer somewhere with `a!`. Look at a `a@ .` It has the old value of `\h`. The current value of \h is now the old value plus the length of the new string plus null . I.e. it should be equal to the value of `a + 6` . You won't normally need to worry about freeing the string but you can by getting the address of the start the string and storing that back into \h with `a @ \h !`. Now the memory is free to be reused by something else. The value of `\h` points to the top of a heap that grows upwards. You can set the value of `\h` lower and that frees up the memory.



====

# 30-12-2022
SJ can i ask a ques on mint, for a worked example of using &  to get the absolute value. and what it means in the mint system.
ill put this in the tec-1 fb

John Hi Stephen. Sorry I didn't get the alert. Just saw this now.
```&``` means and and it works like the z80. So if you want to mask the bottom two bits from ```#1234``` you do
``` #1234 #3 & ```
Keep in mind that in Mint 
```false = 0 and true = 1```

## Absolute... 
I can't remember right now. I don't think it's built in so you need to negate if the sign in negative. Because Mint doesn't really handle signed numbers very well there might be some issues. Here's a guess for now ```#1234 " #8000 & 0= (_)``` so Duplicate value mask high bit, convert to true/false ```(0=)``` . If true, then negate. Honestly I don't know if that will work. I really should have built abs in to the language. I used to have a sign operator but I guess that got thrown out to save space. 

The language will be revised soon to take feedback so if you have any thoughts please let me know. I think some of those mathematical things could be improved. We should do a zoom conversation at some point. I've got a few things to discuss with you.

Looking at Facebook... Yes your solution is the correct. ```_``` is actually a negate operator so it's used to represent negative numbers by negating the positive number, ie ```10_``` is really ```+10``` negate. 

## The negate operator 
is literally ```0$-``` in its implementation

## Siena  

I'm currently working on a new language for the tec-1 called Siena, you can see it on my GitHub repos. It is still an rpn forth like language but it will be simpler to use. It doesn't have any stack programming operators, no dup, drop, swap. It uses a single stack and has arguments like C 
```
:double { $1 $1 + } def

33 double

66
```
You can see that variables are not restricted to a..z A..Z etc

I'm still working out the control structures but it is already close to where I want it. Programming will be higher level and more powerful than Mint but the language will still be small. Also it displays 16bit decimals numbers correctly with a sign. Hex numbers remain unsigned. 

There are several things I learned implementing Firth and Mint. In my opinion forth style languages are too hard for humans. Stack manipulation is distracting. Single stack languages like C or Pascal use a concept called stack frames to pass arguments. This means that you don't need to shuffle the stack to get arguments because they have a fixed location (accessed by ```$1...$9``) and these are removed automatically when the function returns. The only downside is that functions now only return a single value (number or pointer). 

Memory operations have been simplified by adding an access mode
```
bytes [ 1 2 3 ] 
1 ? 10 !

[ 1 10 3 ]


words [ 100 200 300 ] 
1 ? 10 !

[ 100 10 300 ]
```

bytes and words are commands to switch the mode from byte mode to word mode. ```?``` returns the address of the array index based on the mode. ```@ and !``` remain the same as the forth equivalents except that they understand whether to use bytes or words.

SJ notes https://github.com/SteveJustin1963/tec-Siena


## Imperative vs Streams 
Right now Siena is an interpreter but I'm experimenting with whether I can make it a full forth style threaded compiler. I'm also adding a simple kind of object oriented programming to it (not implemented yet). The idea is to enable easier programming of hardware. The programmer doesn't think in terms of commands (this is called imperative programming) but in terms of streams of events which can then be filtered and transformed.

The programmer connects to a stream of keypresses or interrupts or whatever. Filters for the events it cares about, translates those events into something else and then pushes them to an output peripheral. The thing about streams is that you write code using small functions. Your code does not make much use of if..then or loops. A program is a stream which gets subscribed to a source or attached to a sink. A stream can be pushed or pulled depending on whether the source originates events (interrupts, keypresses) or is driven by something else (polled).

Anyway my thinking is that a programming language for the tec-1 should be more about ```reacting to hardware```. Streams are more like digital logic which has a flow running through it. Digital logic is really a type of functional programming where gates are like functions. I think this enables a more mathematical approach to programming.

## reactive functional programming 
Note I didn't invent this, there is already a field of programming called reactive functional programming which is what is motivating this work.
Anyway I just thought I'd tell you about this because you are the only one who uses Mint. I will continue to improve Mint as well. Ken Boak wants to write a version of Mint in C for implementation on other CPUs. Siena though has been occupying most of my thinking lately. Personally I think this will be a far more useful language once I complete the more ambitious reactive stuff. Even now though I think it's a pretty nice language

Probably a better thing for me to talk about right now is how are you going? What are you working on and can I help you? MINT I know is challenging to write with but i believe it could be improved. Let me know if there's anything you need

SJ-  really appreciate your help, John! Your answer was really useful and provided me with some valuable information. I still have a fondness for MINT, but your response has definitely given me a broader perspective. The reactive programming approach really caught my attention and sparked my curiosity.

### abs in mint
use ```0$-```  . neg numbers are stored as 0-x, so 0-1 =65535, if i put in a 2 comp of say 10, so use ```10_```, then stack = 65526, so to get abs, swap with a 0 then sub, the we get pos integer or the abs.

---

## if-then-else construct 
in many programming languages. It works like this:

```if condition then
    execute this code
else
    execute this code instead
```
The condition is a boolean expression that is evaluated as either true or false. If the condition is true, then the code in the then block is executed. If the condition is false, then the code in the else block is executed.

```
0(will not execute)

1(will execute)

0(wont)(will)

1(will)(wont)
```

The point is that if a set of parentheses use in a loop or an IF is IMMEDIATELY followed by another set of parentheses then the second one will act as a ELSE. It's a bit quirky but it works

3<2(true)(false)
true

0(`will not execute`)(`will execute`) 

1(`will execute`)(`will not execute`)

## Nesting 
is a requirement! its fully operational and working in MINY. 
The control structures are a bit quirky in Mint but they work.

## when coding i found it easy to write ```.s```
to remind me where that invisible stack pulls in. then dump them out when done.
Yeah you really need to watch the stack closely with every operation.
Try to keep your definitions short and only use one two (or sometimes three arguments) to keep things sane.

## Array support 
is very basic. For arrays of 16 bit numbers you need multiply the index by 2 and to add it to the address of the array
```[ 1 2 3 ] a !```
Stores address of start of array in variable a
```a 1 2* + @ .``` Or ```a 1 {+ @ .``` Prints 2 
```100 a 2 2* + !``` Or ```100 a 2{+ !``` Stores 100 in the last location ```i.e. [ 1 2 100 ]```

===


## Video transcript 

