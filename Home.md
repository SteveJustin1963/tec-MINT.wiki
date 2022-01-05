Welcome to the tec-MINT wiki!


## chat log

JH ans SJ
Jan 2, 2021, 

 
Hey Stephen, I've been talking a bit with Sandor, the one who wrote C code that code you were trying to understand a few months ago. 
I agree we need to bring it to the z80. It's much simpler than forth to implement

HNY John ! Thanks for agreeing, I went for it like a candy eyed child, compact, fast, sweet and most of all esoteric. 
For its code size, an experienced programmer could z80 it, in short time. 

Sandor is also Hungarian like me, though he is from the old world and I from Sydney, none the less we connected as friends. 
I found it hard to keep up with his knowledge in chats, but his humour and skill is up there.
Yes Sandor is good value. He kept sending me cryptic bits of code until I decided to start paying attention. 

It's a nice little language it's just interpreted not compiled so it's not really a forth but it shares a lot in common with it. 
Our actually works be hard to compile it so it could be made as fast as forth or faster with a bit of work. 
I think it might be a good candidate for programming the TEC-1 (although the serial io problem remains to be solved). 

That sample C code he sent is ridiculously compressed and stripped of any helpful variable names 
but the execution model it uses is incredibly simple because it only works with characters (with a few exceptions), 
this means that everything, commands, variables, user defined functions are just one character 
so they can be looked up in a table with 127 slots. 
This makes the reading from the input and the looking up of the routine to execute very simple. 
You device your own function with {X .... } 
And all that does is put the address of the body into the table 
so that when it sees X, its just looks up that address. 
Because it's interpreted, it executes the source code, not any compiled code. 

Anyway I wouldn't bother trying to understand the code he gave you, 
you need an expanded and commented version. 
Brian linked to a stable sure with by someone else, he refactored the code so you might want to look at that. 
 
Meanwhile I have written a version of it in JavaScript called ts-stable which is on my GitHub. 
- https://github.com/jhlagado/ts-stable
You can see a working version of it running here 
- https://jhlagado.github.io/ts-stable/

I'll be working on some things related to this. 
I think a Z80 version once I've finished playing with JavaScript and C versions.
jhlagado/ts-stable
github.com

Feb 7, 2021
Hi i want to run your forth only in ram from 800-3000, 6 stacked 2k ram chips. 
what is the correct config for constants.z80 file ? so it all fits in there? thanks

Hi Stephen 
I have a series of constants declared in a file. 
I guess it could be moved up into ram but there's still the serial communicated. 
Right now that's expecting a routine at 38h because of interrupt mode 1. 
Forth is written to start at 0 because that's where reset puts the PC but if you can jump to 800 then the code could be moved there. 
I can test all this but what about the interrupt vector problem? 
There are ways around then but interrupt mode 2 is fairly complicated

thanks John, Ill have to study on int modes. 

btw whats the way to find each code block for each forth word? 
was hoping to use them as subs in asm code am writing.
Each forth word has a label with its name on it. 
So the name usually follows the ascii chars in the word. 
For example; add word is called PLUS the multiply is STAR etc.
it's easier to call machine code from Forth than the other way round. 
I can explain the way the forth engine works but that would probably be easier over a Zoom chat sometime. 
Basically you have two pointers HL and DE which point at the current and next instruction. 
You need to set it up right before you call a Forth word and getting back again. 
Also Forth has special uses for the BC and the IX registers. 
So my advice is for you to write your to level routines in Forth and only call into machine code routines when needed to speed them up.

Jun 1, 2021
Let me know if you need more help on Forth. 
When I implemented Firth I was still pretty much a beginner in the language. 
I'm currently working on an updated and I think better version of Forth to run on the Z80. 
The goal with a little help on the hardware side from Craig Jones is a practical Forth development system.

Jun 7, 2021
i looked at ur zedforth, compiles to 4.5k, wow almost fits.
it's coming along. I'm not sure what the size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. 
this will be a more complete Forth than Firth.
although I may mix more of the code between the two projects to get the right mix.
you should be able to read the zedforth more easily, 
this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. 
you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor, 
it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them 😡)

I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable.
my plan is for a series of posts on how zedforth works in the tec-1 group 
because there's not enough Forth talk in that group! 😁 
but not until I've got it running on real hardware. 
Nothing abstract or simulated.

yes forth chat is needed in the tec1 group. when combined with a little hardware were off.  
maybe if we also had a 4-command forth. ie (read, write, run, asm) that concatenates between :....; i can throw projects into the group.

yeah a Forth style assembler is really needed. they exist, normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. I need to think about that a bit more.

awesome. Im all for this creative retro. analysis, splitting the z80 atom. 
all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. 
but ur right. its amazing how fancy the assembler syntax gets and its parallel forth universe buddy.
the 3 dimensional asm universe plus the firth macro dimension and worm hole concatenation.
the four-command forth would be stripped firth and add asm inline? its like subtractive programming?
also, i found out the other day the out() can output three bytes simultaneously on data and addresses lines

yes that's one of those z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. One of the tedious things about assembly for the z80 is that it has over 700 instruction really do all that much. you could imagine a series of Forth compile time words that worked more like this

( add two numbers n n -- n )
: + C! add ;

or something. I need to think about this a bit more.

Jul 29
HI John. appreciate your devotion and quality of all your public communication. I struggle with that. Btw i saw your zedforth, wow its tiny. is it finished? ur reddit post was interesting with balancing out register use statistically. Sydney lock down keeps me in front of the pc too much. Found a wiki on dynamic programming; seems so much like forth again. Efficient use of small powerful algorithm with efficient register use seem key to all this fun.

Hi Stephen, ZedForth is tiny because it's mostly empty! It's under active development at the moment but it's really unfinished so don't infer too much from it just yet. 
I am writing this the "right way" this time but using Test Driven Development (TDD) strategies as much as possible. 
It would  be worth checking in every few days to see the progress of you're interested. 
Start by looking at TEST.Z80 and I'll be adding to our piece by piece.

For a more complete Forth take a look at stc-forth which I think you will find more understandable than Firth. It doesn't use weird macros and stc stands for subroutine threaded code which is a little less mystical than direct threaded Forths like camel forth. It's really just a bunch of subroutine calls.

After getting a fair way down the track I started thinking that these Forths I was building were not performant enough so I started to look closer at my design decisions and started comparing and measuring different execution strategies. I have now decided that trying to design the fastest Forth available for the z80 is a worthy goal. 

Forth is basically a compiler so I'm wanting it to generate a better quality of machine code that runs fast. I really hadn't been concentrating enough on this performance aspect until now. I'll be presenting something at this month's Forth 2020 meeting. I'll send you the video of its any good.

This is all part of a project that I'm doing with Craig Jones although he is probably running out of patience with me. 
ZedForth is my third attempt. I hope to get out of this cycle of writing and rewriting Forth! 
Eventually we will have a decent Forth so that people can stop running BASIC 🤮
August 9

hi John. is it time to test drive Zed yet?

Good question! 🙂 Still a week or two away. 
I've got most of the parts in place but right now it can only run tests, not the command line.
But it will be faster. You can see I've started a series of posts on the assembly language that is backing it.

I'm preparing a talk for this week's forth 2020 zoom. 
I would have liked to have finished it of course. 
It just takes a while in assembler

cool. good things take time. i goofed up my 8.8.8 driver board
it so cool there is all this comp science going on.

What are you up to with that?

Yeah it's really happening. I see Ken made you an admin of Minimalist Computing as well.

I'm trying to just get more done in the programming side because I'm not really that deep into the hardware. 
Still needing to get a working Forth for the Southern Cross

i didn't know that. thanks Ken. 
the 8.8.8. driver 512 led control

Just checked again. Huh sorry. 
I thought I saw your name there. it was a mistake. 
I guess I was looking at the TEC group

And led cube? Ok
cube of fun. yes. will post soon
Awesome!

October 1
copy of letter to CM in May
Steve Justin <stevejustin1963@gmail.com>
May 21, 2019, 11:14 AM
to: chipchuck@colorforth.com

HI Chuck,
I am honored to be able to contact you. I am part of a group of old farts (I am 56) who love working with vintage computers and especially an Australian home grown Z80 computer called the TEC-1 designed in 1983.
I am a big fan of your forth, having only discovering it in 2018. I love sticking it to the big guy and opposing the establishment with the small TEC-1.
Perhaps you have had enough of coding, but could I commission you and pay you to write a forth for our beloved TEC-1 computer? It would be historic for us and a lasting legacy of your genius.
 
Love from down under
Yours,
Stephen Justin
 --
 
Charles Moore <charleshmoore@icloud.com>
May 23, 2019, 8:02 AM
to me
 
Sorry. Been there done that. I’ve put Forth on many platforms, though not the Z80.
 
I’m busy with a new version for the PC, based on colorForth. As usual, it’ll be very different from classic Forth.
 
Thanks for your interest.
 
--
JH; I can imagine he is not at all interested in 8 bit systems. He's not even interested in standard Forth but his more recent dialect. 
Forth is really most comfortable on 16 bit and up (he designed it on a 16? bit minicomputer originally).
Never the less it's great that he replied.

After you coming along the the zoom next week?

yes i will come, i dont know how to participate in zoom have never used it, guess ill stay passive. have watched almost all the zoom episodes. so many nice ideas, using fpga is very interesting. but have not given up on 8 bit. as i get better over the years i hope i can contribute more than just tokens.

October 1
JH; I'm happy to help you practice if you haven't used zoom before. 
You won't need to do anything but we often go around letting new people introduce themselves for a few minutes. 
Mark will be and maybe some others from the TEC group I don't know.

There will be two hours of presentations (I'm not sure what will happen this time because of Chuck) after that it's informal chatter but I know it will be very late by then (1am) 

8 bit is still good and let's face everything else builds on this foundation. 
I'm still working on my Zedforth version. 
It's progressing well but I've been given a big job at work which had consumed all my free time. 
Hopefully I'll have more time in a week or two.

I will continue documenting, something I started with Firth but you will have a better Forth to learn from with ZedForth. 
It should end up a lot faster too.

sj; was looking at https://github.com/jhlagado/zedforth there is no main.z80 file
GitHub - jhlagado/zedforth
github.com

Yes it's not finished yet. 
The only way to run it is to run the tests. 
I'll create main once everything is in place. Still missing a lot of the interpreter.

This is Test Driven Development. Write a test for a piece of functionality which fails (because it doesn't exists yet) and then write as much of it as needed to make it pass. Then write another test... repeat.

It builds up code that this better tested and needs less debugging to get it working. I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). 

You can understand the tests. They are in files ending with .test.z80

_test

.... Some code you want to test here

_end

.... Some code that pushes values on the stack

_expect "error message if test fails"

The test runs and leaves some items on the stack. Calculates a checksum.
The next bit pushes the values that the code is expected to leave on the stack. Calculates a checksum. 
If the two checksums don't match then abort and print the message.
Otherwise run the next test.

The checksums are a number that represents the values pushed on the stack and the number of items pushed.

Cool. Feel free to ask any questions you might have. The documentation is out of date.

The main thing is that the z80 stack is used for data (not addresses). The return stack is pointed to by BC' (the alternative BC). I use BC' DE' and HL' heavily for execution.

Meanwhile I use HL for the top of the data stack (saves unnecessary pushes and pops). IX, BC and DE are spare. I use IY as a fast way to jump.

Zoom;

.I'm not sure how long you lasted. It was a bit of a train wreck for the first two hours unfortunately but we did manage to get it into a proper q&a session eventually. I was a bit annoyed at the beginning tbh. there will be a video uploaded in a few days

October 10
JH;
https://youtu.be/zMfdef-nYGY
GA144 Powered by Lemonade-Bleach Battery
youtube.com

This is Chuck Moore's last Forth chip, the GA144. It's so low powered you can run it from a battery made with lemon juice and bleach.

5 Dec 2021

Hi Stephen!

Mint is going to rock the TEC-1. or at least I hope you'll like it.
It's very close to complete and should run on a classic TEC-1 even without a 6850 ACIA

HI John, wow that's good news, rock it!! you guys work so quietly, 
i feel like no ones doing anything, but it's not true. 
High compliments to you and the the teams doing all this. 
Will be splendid to read the details and i am behind any effort to spread the news.

Yeah we've been pretty quiet. I know Ken would have liked to post something but I told him to not make any announcements until we have video proof of it running on the TEC. 
Hopefully we can get people interested enough to try it. 
It's kind of a TEC-1 exclusive right now 😂 
but obviously it can be made to work anywhere.

wow, It fits in just 2K and you can imagine how much squeezing I had to do to get it to fit! I think it's going to pretty fast and will run with Bit-banged io. Craig is working on that part of course. and Ken Boak.
We are working on the documentation. 
- https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md

Ken B did a great first draft but we are now working on better examples. 
I think this current document just shows you the basics of stack manipulation and arithmetic but now I've got Ken working on practical projects and the result is getting better.

- GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com

My contention has always been you need to use the language in order to understand it.
Yes otherwise you're just narrating a language specification.

The Mint language as you know started out as Ken's little language other but I've basically taken over the entire project 
and turned it into a very cut down Forth. 
I used my experience implementing Sandor's STABLE language to fix the original MINT but all the really good ideas come from my experience in writing Forth systems. So a blend of 3 or more!! roll ur own!! John "Exactly !" The result is pretty impressive. It even comes with a few things that Forth doesn't have out of the box like arrays. It's a batteries included language. 

sj; cool, have u been inspired by APL style ?

jh; I confess I still need to study APL but I have been inspired by other array processing languages 
so it's easy to write, reduce, map and filter routines.

You can see how to reduce an array here 
- https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md

Yeah I feel APL has a passionate following like other unappreciated but powerful languages. 
I need to spend some time with it eventually

sj; i have a copy of the apl 8080 source code, off then net.

Hmm ok I can read 8080 or at least I used to be able to! It's my first microprocessor

sj; i want to bridge the analog computing gap as well, B Ulmann does great things.

this is exciting; have to match the projects to the new MINT and explore the project universe

You know Bernd wrote his own APL style forth language

yes i saw that somewhere

I feel this is the right combination you've been looking for. 
To be honest i think it's better than Forth at least as a the starting point. 
I still need to make it more powerful to handle bigger projects

yes agree, i hope it will grow and evolve

At this stage with the 2K limit I had to leave out some features. 
I'm working with Craig to then design it to work with 8K. Then I think it will be very capable. 
Even now there are parts of it that are written in Mint itself. 
The text line editor and the backspace handler is written in Mint 😅

so right now mint can do prog, drive and read ports etc ? John- Yes, You can do anything that machine code can do including 
accessing all the TEC-1 hardware

so right now i could burn a rom drop it in and bang to port ? John -Yes

That might make exploration of hardware easier, even if you end up rewriting it in machine code after prototyping in mint

To output a byte to port one you go: 
- #FF 1 \O

#FF is just hex notation. It could have been 255 1 \O

what bang port talks to the terminal
jh; I'm not sure about that part. 
Craig has all the details. 
It seems pretty straightforward code though. 
Less than 200 bytes for bit banging. Even less for 6850. It requires a 4mhz crystal try be accurate.
And it talks at 4000 baud. You can go faster with the chip /4800 baud

as long as u got the right baud crystal i think its just a divisor

Yes that's how it works I think. It's basically whatever Craig did on the original Southern Cross.
It doesn't use interrupts so it's more limited but it's amazing that it works as well as it does.
With an interrupt driven acia you can paste text into your terminal program and the TEC can receive it as fast as you can send it. 
With bit bang you paste with a delay in each character but it actually works just fine apart from that.
So you can edit your program on your laptop and use cut and paste to get code sent to Mint.
the delay is a terminal feature. 

use Tera Term - Terminal Emulator for Windows
- https://ttssh2.osdn.jp/index.html.en

JH; Yes I wanted you to know first what's planned. 
I think we will have a ROM ready shortly so the plan is to announce in December. 
Sooner the better but Craig wants to get some issues fixed on his 6850 board.
Yeah I want it to work. It has automated tests so I'm pretty confident it will work. 
It means I can refactor code without fear of breaking things without knowing it.
It already runs in asm80 of course. You could try it out there 
- https://github.com/monsonite/MINT

You just import the repo into asm80 and emulate the file TEC-1ROM10.z80

Apparently the word "refactor code" was not used before the forth community coined the term in the 1980s. It's very mathematical of course but programming with a stack is very similar to doing algebra. It's a common term in software engineering.

1 2 + .
00003

I would have preferred to drop the leading zeros.
This is Ken's code. One day I'll fix it so it just shows 3 😉.

No dictionary so it's just all the symbols plus many alt combinations

To count to 100 

10(.)

They at least start aligned like hex numbers do

With nearly nothing spare any improvements will have to wait

The README has the whole language in a table

You declare a definition but can only use 26 upper case letters

:A hello World ;

Yes think of it like a zx81 basic but in 2k instead of 8k, And faster I think. More like a Jupiter Ace but 2k, 
Did I mention it was 2k 😅, I think you will have an easier time reading and understand this code, It's way simpler 
to read (and frankly develop and debug) than Firth 😍😍

If you define a few definitions you can list them by pressing crtl-L

You can edit an old definition with ctrl-E, It will ask you which letter to edit, You can use all the lower case letters as variables. 
Many commands are accessed by a \   .

You can see the state of the stack with ctrl-P

Honestly Stephen I think any feedback you can give would be a big help

as a noob I will stumble on something interesting

No I try to keep the README up to date. The documentation might lag a bit but it's pretty good

Just allow some time to get it. The great thing is that you have these variables a..z to use so you don't need to do as much stack juggling as Forth

A secret (less documented) is that you actually have \a..\z to use as well so that's 52 variables

= 16 bit comparison EQ

\> (>) 16-bit comparison GT

In markdown you need to escape > as \> otherwise it treats it like an indentation

User Definitions
Symbol	Description	Effect
:č	define a new word DEF	
;	end of user definition END	
?č	get the address of the def	-- adr

NOTE: "č" is an uppercase letter immediately following opcode which is the name of the definition

Ok I used a symbol to mark a character following

:A ....... ;

I could have said

:<char>...........;

You can run the definition by using \G

?A\G would do the same thing as simply A

Yeah I think the wording needs correction.

I use the word opcode but there are user defined definitions and built in operations. They are both a single character

sj; i trigger on opcode as z80 , its mintcode, jh; I'll probably call them operations, 
But getting the language right is certainly an issue. No I appreciate it. 
This is exactly the time to all questions. 
Better now than once you've learned and memorised ask the WTFs 😂

Because everyone at this stage is a noob. There's a lot that will be familiar but the syntax is new.

also " means duplicate the top of the stack. 
Why? Because there are two ticks side by side

In forth that's DUP
' means drop the top of the stack. Why because it's a single tick by itself.
That's DROP in forth.
Yeah most are ok once you've learned them. They make sense like & | ^ ~ for. AND OR XOR INVERT.
There is a weird one that I will blame Ken for 😂 { means shift left and } means shift right.
You get used to it. Most things are learned quickly. (....) is a loop. You put a number at the start.
But a loop that goes only once it's like an IF THEN. 
So if the number is 0 that's considered false and the (...) Won't run. 
If it's 1 it's considered true and runs once.
Read the documentation I linked to earlier 
- https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md

The README is a very brief summary the documentation is like 9 chapters so far.
This is like a tutorial. I think it's good, Ken did all the work. 
I just think it only scratches the surface of what you can do with Mint so we are working on much deeper examples than the see here.
bug free ? I think so, but it's not very tolerant of user errors right now so it can crash. 
For example you can crash it with a ; if there's not a matching : .
catching errors takes space so not needed if u know what ur doing.
But I don't think there are actual bugs. That's what my tests are for.
sj; maybe write a program in mint to check your mint program. 
I would like to make things nicer. Crashes are not good.

John , lets call it "Mint Lint",  yeah!
I think I will have space after I optimise the code. But I'm resisting the urge to rewrite it from scratch right now. 
Too many Forth rewrites...I need to release version 1.0 before looking at that.

True id like to write most utilities in Mint.
You will see a file there test.z80 it has a lot of tests.
You can learn Mint but looking at it BUT unfortunately the assembler forces me to write \ as \\ .
so you need to remove the second \ before typing the code onto the MINT command line.
So you can do an array of 16 bit values by simply typing [ 1 2 3 ] Mint will allocate the array and return a pointer to it on the stack 
and the length.

You can declare a byte array by doing \[ 1 2 3 ] and it returns the address and length in bytes.
That's pretty powerful for a simple language. 
I want to do strings as well but ran out of room. Next version.
But you can print strings of text by typing hello, That's the backtick ` not ' .
So anyway that's a lot to take in right now. Do feel free to ask me any questions, 
I'd appreciate any time you put into it.

### SJ and CJ

mint nice work

Craig Jones; My job is getting it to run on the TEC/SC so I have to learn how to program it myself, I'm not a Forth guy either so it's going to be a steep learning curve! I think Ken and John have squeezed a lot into the 2k space of the original TEC ROM.

i hope it works out, me too new learning ahead. i hope mint will run thru a serial port

Craig Jones; Yes, It only runs through a serial port, The whole idea is to get it to run on an old TEC-1, 2k rom 2k ram.
Of course you need to add a serial port to the original TEC, it will support either bit bang like the SC or 6850 ACIA. your APU board would be perfect!

cool and the maths chip as well so mint can do higher maths i hope

Craig Jones; Of course! it's all part of the fun!😂😉

the port addressing needs a new circuit per CH advice, if u can pencil me a cct ill make new boards, or ill take a stab

Craig Jones; Yes, we will have to do a mod on the TEC board to gain some IO,  I will talk to CH and get his thoughts.
I am about a day away from trying the APU, so don't get too excited about another rev until we get it fully working!

Craig Jones; My job is getting it to run on the TEC/SC so I have to learn how to program it myself, I'm not a Forth guy either so it's going to be a steep learning curve! I think Ken and John have squeezed a lot into the 2k space of the original TEC ROM.

i hope it works out, me too new learning ahead. i hope mint will run thru a serial port

Craig Jones; Yes, It only runs through a serial port, The whole idea is to get it to run on an old TEC-1, 2k rom 2k ram.
Of course you need to add a serial port to the original TEC, it will support either bit bang like the SC or 6850 ACIA. your APU board would be perfect!

cool and the maths chip as well so mint can do higher maths i hope

Craig Jones; Of course! it's all part of the fun!😂😉

the port addressing needs a new circuit per CH advice, if u can pencil me a cct ill make new boards, or ill take a stab

Craig Jones; Yes, we will have to do a mod on the TEC board to gain some IO,  I will talk to CH and get his thoughts.
I am about a day away from trying the APU, so don't get too excited about another rev until we get it fully working!


### 11dec2021 
SJ and JH

56000 44 / .
00032
.
01272

hi what is the 32 ?

I'm not sure if it's documented well but it's the remainder, 56000 modulo 44

Sorry I meant to type more and got distracted. So the / is really "/ mod" and it returns two values. If you just want the whole number division you drop the modulus part.

56000 44 / '

If you want just the modulus you swap the results and drop the division part

56000 44 / $'

This means that every division is basically a fraction 

56000 / 44 = 1272 32/44

No floating point arithmetic but no loss of accuracy either.

(apart from 16 bit accuracy)


### 16 dec 2001
sj and jh


HI John sorry to distrub in day time, quick ques, is it time to burn a rom from git/mint and try in tec1-d ?

Hi Stephen, it's a little early because Chris is still working on the low level routines and hasn't merged them back to the main repo yet.
I think the place to look right now is https://github.com/crsjones/MINT where there is working code for the TEC-1F

GitHub - crsjones/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com

You'll need a bit banged serial connected to the TEC-1D, you can probably then run Chris's serial monitor. Once that is going Mint should drop in just fine

We will be making a release shortly with everything in one place

thanks for answer. sorry to bug in the day

No problem at all. Text any time. I'll reply when I'm able to


Hi Stephen, we have put a fork of Mint and the Mint documentation into the tec1group. This will be the place where all the tec1 specifics will be made available in the next few days https://github.com/tec1group/MINT and https://github.com/tec1group/MINT-Documentation. You can see an example of creating a counter on the tec1 displays here https://github.com/tec1group/MINT-Documentation/blob/main/counter.md

GitHub - tec1group/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com


excellent, well done!!!

am in ur debt

It's shaping up to be pretty good. I'm pretty happy with it.

We measured some rough speeds, Mint is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see

so for a 4 mhz clock is that like 40khz ? can a ratio be estimated ?

like a 400 MHz clock


we need to come up with more representative programs in native and mint to get a fair comparison, right now we are just doing raw loops with noting in them

On a 4Mhz Z80 run Mint, it would be a 10th of the speed of native, that's a guess, so that means it would act like a native z80 running at 400 KHz

wow thats fast, i am cracking to code on it

Given that the original tec-1 ran at like 100Khz and Mon-1 expects that to do the music, I think we have enough speed. 😉 I was worried about this for a while but it seems pretty good. I need to give it more realistic benchmarks though, ones with calculations before I make too many claims.

Yeah take a look at this example because it uses a number of Mint concepts, you can use the documentation https://github.com/tec1group/MINT-Documentation/blob/main/counter.md for more explanations or just ask me

GitHub - tec1group/MINT-Documentation: Markdown documentation for MINT
github.com

documentation: https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md

GitHub - tec1group/MINT-Documentation: Markdown documentation for MINT
github.com


I really don't know why BASIC was the only option back in the 1980s, There was one Forth based Sinclair clone but not much else

These days its all MicroPython but thats slow too on small machines

maybe the change was so radical, forth can look off world to the lazy eye. it's a good ques. maybe the syntax put pll off. i think its super good
or the lack of higherlevel maths

Yeah it's probably fell between the stools, neither machine code nor high level language. The target for Mint is for machine code programmers who want to prototype quickly. The interactivity and no assembler or compiler is the main selling point. But you still need to understand bits, bytes, memory and ports

its perfect 😍 i want to write a sine function, or log or roots

I think you'll find it useful

Ok let me assist you because there's probably a lot to learn for both of us.

sure, pls

The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. Also I though Mint is easier to use than Forth. Anything you learn in Mint can be applied to Forth however

The best thing is there are lots of global variables available so you can get away with less stack juggling

i thought of that so many variables and forth is just a stack. perhaps a first step is take all the regular forth words and line up to mint, then write mint code to bridge all the gaps them build up from there; to evolv a libry

Yes. I mean you can create variables in Forth but I find variables easier especially while learning and still trying things out.

the var will be like basic is

The system is still limited though, keep in mind it's a 2K language but we can explore how to work with those limitations and to expand and improve them

Yes like BASIC

Tiny basic, the smallest basic is 4k

can i ask, as u code in mint, its filling the 2k ram, if i add more ram i can gorw the code

Yes

cool

i was worried it was like ramless, just rom, but thats just wrong

i shud look at the asm and understand it

No it uses a heap, you don't always have the use the variables. You can create arrays of any length in memory

Yeah a big part of introducing Mint to the TEC-1 group should be the explain how the ROM works

yes

trampoline seemed new

That's a definite speed feature I learned from Australian forther Peter Jackaki. It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double

cool

But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page (hence the"trampoline" which is Ken's term he learned from the Gigatron guys), So you put you primitives in that first page and jump out for the longer routines

A byte gives you one in 256 bytes to jump to. You can put a routine right there or a jump. Short really common routines are inlined in the 256 bytes but you can't fit everything in there. So all the classics are there like dup, drop, swap etc

so the classic toggle a led, what wud the mint code look like ?

If it's on say port 2, bit 1

1 2\O 0 2\O

2\I reads the port and puts the result in the stack

\I and \O are examples of \ commands, that's how I expanded the vocabulary from tiny languages like STABLE and made it more capable like Forth

cool.. so we can make code example retro spectivly to all past code examples issues TE10-16

Yes exactly

i think revisiting all past asm code proj shud be converted to mint, that will prov how good it is

I think they would make good examples.

A flashing LED might need a delay so maybe 😃 1000() ;

and take code expls from basic and convert to mint, or from fortran, or from python

There are some advanced examples.

I implemented map, reduce and filter over arrays

there is a text book on scientifc forth, thats worth conversion to mint as well, i still dont undrsnd arrays, i know in math but not sure in cpde

I'll demonstrate. There is a lot of power in arrays.
Don't worry about understanding this yet. 
Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md

GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com

It shows how you can do a bunch of different actions with little code

I hope you find this useful. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. So Mint is not meant to be advanced. Hopefully we can improve it to make it more useful.

I think Craig is enjoying playing with it with his hardware so I think it may work out good for a few people who like to make things. I'm not expecting it to be a good success outside of say three or four people in the group.

Any way I'd say your interest in forth on the TEC-1 was a big part of the reason why Mint exists

really? yes i am manic for it. lol. what wud it take to get our 250 member to say wow, and get involved? have do find some outstanding project to put it 

Yes for sure. I had you in mind as my target  🎯 😉audience

Yeah we have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it I think

It's a lot easier for people to make hardware than to write software. There are some exceptions like Brian but most are hardware first people

You can embed Mint in your machine code very easily too

CALL enter
.cstr "Hello World"
JP (IY)


You need Mint to be in memory but then you can have your own code in rom too

so call mint from asm, as well as call asm form mint

zzzz prints zzzz in Mint

Yes to call ASM from Mint

You could load some code in an array

\[ #c3 00 00 c9 ] \X

That's just one way but \X executes machine code

I'll need to check but RET returns you to Mint

So you will find some Mint code inside the ROM

I handled a few things like printing the stack and driving the backspace key using Mint code

to list the words or something

Ctrl-L lists the words

You use ? To get the address of a definition

:A 100 . ;

?A gets you the address of this definition

?A \G  would run the Mint code at this address

\G executes Mint code

\X executes machine code

There's a lot there and the documentation is still a bit basic. Check the README for a brief explanation of all the commands

But it's only 2K so you'll learn a lot just from reading the source

I like try talk about this stuff! I'll give you time to try stuff out. I don't want to overwhelm you with too much information. But please don't hesitate to ask me any time. I can always respond when I'm free to. I'm keen to hear what you think about it.

ok will do, thanks john.

Cheers Stephen. Chat again soon.
John Hardy
10-4

John Hardy
I haven't thought much about those stuff before the TEC-1! I used to have a CB radio

oh its 73 i googleed it

there will be a radio project for the tec1. am cooking one

Ok that sounds interesting. You always have things on the go

when i bottom out with lack of skill um a coma running to ya

Well definitely do it. We'll solve it in Mint

====
\
Oh one more thing
John
John Hardy
You sent
yes
You sent
am drooling
You sent
CJ is doing serious work
John
John Hardy
It's really good for hardware. Yeah I think he's digging it 😄
You sent
You sent
super
You sent
why not put htis on the tec-1 site looks like its really working
John
John Hardy
Yeah we'll definitely do it shortly
You sent
ok ill leave it to the team,. super
John
I think Craig wants to do the 7 segments first because it's very TEC-1
John
John Hardy
Yeah cheers. I just thought you'd like to see it working
You sent
yes thanks now cant sleep
You sent
jokes
John
John Hardy
😆
12/18/21, 12:01 pm
John
John Hardy
Hi Stephen. Just to let you know, we'll be doing the first Mint post this evening. 

The TEC-1 Mint ROM code is already up on the tec1group/MINT repo
12/18/21, 1:02 pm
You sent
super
12/21/21, 10:33 am
You sent
crt-p then . . . . . . . then ctr-p weird numbers
You sent
=>                                                                            

                                                                                
......                                                                        

00000 00000 00000 00000 00000 00000                                             
=> 0901 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 

8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 
8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 
8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 8BC3 
8BC3 8BC3 MINT V1.0                                                             
                                                                                
......                                                                        

65534 65534 65534 65534 65534 02172                                             
John
Hmm, that's a bug
John
Hmm I know what it is
John
This is the latest code right?
John
John Hardy
I made some changes last night which might have caused it
You sent
from site https://github.com/monsonite/MINT

GitHub - monsonite/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
You sent
i was trying to crash it thwoing stuff at it
You sent
like letters and number s then ctr-p then lots of dots .....
You sent
seems have to be careful, thats ok
You sent
am going thru the readme learing ch by chap
John
John Hardy
I am trying to make it robust but it looks like I broke something. So keep throwing stuff at it. I'll try to fix it. I think I've seen the bug come up
You sent
cool
John replied to you
Original message:
am going thru the readme learing ch by chap
John Hardy
Excellent!
You sent
i have no excuse not to code now!!
John
John Hardy
I'm writing another tutorial in addition to this one, a bit more problem oriented
You sent
not coding in mint excludes you from tec-1 club, haha
John
John
That's a controversial statement! But we can do anything.
John
John Hardy
Brian has shown the most interest apart from you. I'm going to put together more TEC-1 specific examples
You sent
i wudnt exlude any poor souls
John
John Hardy
Check out the Mint-cookbook repo. Only one example in it so far but it will grow over the coming days
You sent
cool will do
John
John Hardy
Also check out the tutorial I'm writing there https://github.com/tec1group/MINT-cookbook/blob/main/mint-tutorial.md

GitHub - tec1group/MINT-cookbook: A place for small projects, tips and recipes related to MINT programming on the TEC-1
github.com
You sent
John
It's slightly different from the text Ken wrote
John
John Hardy
different approach
You sent
12/21/21, 3:45 pm
John
John Hardy
hi Stephen I pushed a quick fix into the repo so you should have a more stable version now. The issue was just with ^P. 
let me know if you see anything else that's not quite right

Just pull again from github into asm80 to get the latest
You sent
You sent
thanks
John
John Hardy
12/21/21, 4:14 pm
You sent
am pushing it to hard
You sent
MINT V1.0                                                                       
                                                                                
1 2 3 4 5 6 7 8 9                                                             

                                                                                
=> 00001 00002 00003 00004 00005 00006 00007 00008 00009                      

                                                                                
..........                                                                    

00009 00008 00007 00006 00005 00004 00003 00002 00001 00000                     
                                                                              

"do the dots again then crft-p, its spills gut and hangs"
.....................                                                         

02174 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00
000 00000 00000 00000 00000 00000 00000 00000                                   
=> 02305 02304 00023 00000 02310 02309 02308 02307 02306 02305 02304 00012 018

47 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000
 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 0
0000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 000
00 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000 00000
 00000 00000 00000 00000 00000 00000 00000 00004 27587 01875 52490 00969 49415 3
9629 32007 39629 31941 51485 49193 65027 10333 65031 10299 65225 07170 08232 650
28 10331 65032 10298 65216 31691 51707 52169 48075 00808 31691 02592 24830 00133
 49959 16590 10128 50703 59001 01955 52511 07967 08015 58904 28549 10537 10537 0
1495 53776 65029 55258 12502 02006 00552 30667 02563 00000 08681 64778 03667 606
83 62744 01910 51771 65043 04611 02674 09075 02574 23533 01875 52483 02563 51481
 02566 10752 05727 34625 54786 18115 00591 52490 03626 02614 12802 32801 64768 1
6105 64768 10025 10541 12832 11808 16418 10280 15664 24412 08749 12612 23597 128
64 24924 00631 52713 64778 01058 21229 47083 02304 08695 08251 65026 29389 32291
 00280 00626 52488 00626 52538 15892 10249 00017 15358 32491 22051 24089 06410 0
1578 02179 53569 15926 06149 31171 06621 00006 04585 64770 08372 32225 59901 586
59 00296 00000 08572 52193 59901 58837 58337 53737 64843 27117 57677 23009 59901
 00613 52713 64997 00038 28416 33229 59901 58649 00006 04577 58845 59901 58703 0
0038 26861 19833 57833 64887 36474 09079 34427 53729 59901 58845 59901 58634 098
39 34657 54794 59901 00000
John
John Hardy
Ok yeah. Underflowing the stack is going to cause issues with the print stack routine. I'll have to see what I can do. The problem with underflows is that the depth of the stack becomes negative. Print Stack is supposed to detect negative numbers but it's not working too well at the moment obviously.
John
John Hardy
If you treat a negative number as a positive one accidentally it's going to be a really big positive number. -1 is $FFFF for example
You sent
i see. my fault tested the metal too hard.
You sent
stay within safe limits better
John
John Hardy
It's good. I will see what can be done to make it more robust.
12/21/21, 5:29 pm
You sent
where do u post the newest git?
John
John Hardy
The latest is at https://github.com/monsonite/MINT the TEC 1 group is gets synchronised manually. I haven't done that yet so use the monsonite one for asm80 emulation

GitHub - monsonite/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
You sent
12/21/21, 5:58 pm
You sent
u disabled ctrl-p
John
John Hardy
I didn't but I might have broken something. I'll have a look. Obviously I haven't had a lot of time today
You sent
pls dont do it now no rush
You sent
it works enough
12/21/21, 6:31 pm
John
John Hardy
John
John Hardy
I've got a few things to look at tonight. I'll let you know when I've got something worth looking at.
You sent
12/21/21, 9:50 pm
John
John Hardy
OK I think I finally fixed the if...then...else mechanism which was also breaking ctrl P

even if you underflow the stack it should still keep working (printing just => for a negative stack depth)

So pull from https://github.com/monsonite/MINT into asm80 and continue to experiment

As long as its the latest code, ctrl-P should work. Please let me know if you cant get it to work. 

Also keep trying to crash the command line. It is valuable info especially if you know the steps that led to the crash. This will help me improve the robustness. Unfortunately crashes ruin the interactive experience so I'm trying to reduce the most common cases.

The piece of code I was trying to get working is \()() .... this is the IF THEN ELSE mechanism of MINT.

You put a condition of TRUE (1) or FALSE (0) in front of \( then you put the "then" clause and close with ) then else clause then follows between ( and ). For example:

2 3 < \(true)(false)

true

The problem I was having was that it wasn't nesting inside loops and I was using that to drive the code behind ctrl-P

Anyway it seems to be working now. Please keep the bug reports coming they are really helpful.

GitHub - monsonite/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
John
2 3 < \(`true`)(`false`)
John
John Hardy
Facebook mangles MINT code but you can preserve code in messenger by starting with ``` on a line by itself and ending with another ``` on a line by itself.
12/21/21, 10:16 pm
You sent
You sent
ctr-p does nothing
John
weird
John
can you see the other ctrl keys do anything?
John
John Hardy
ctrl-L lists your definitions

:A 100. ;

^L
You sent
crt-h is ok
You sent
yep crt-L works
You sent
is it up case P?
John
no any case
John
John Hardy
so you imported the repo from github into asm80 the normal way
You sent
yep
You sent
the number wrapping erors gone
John
John Hardy
MINT.asm line 1257 looks like this?
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)
You sent
wait
You sent
yes same
You sent
'''
You sent
printStk:                   ;= 40
        call ENTER
        .cstr "\\a@2-\\D1-",$22,"\\_0=((",$22,"@\\b@\\(,)(.)2-))'"             
        JP (IY)

;*******************************************************
You sent
''''
You sent
cut past
John
John Hardy
it's weird that it stopped working because i didnt intend that
You sent
emulate also compiles so chnages will take
You sent
i found the problem
John
John Hardy
OK and you are running TEC-1ROM10.z80
You sent
i have a TSR for APL in background i killed it
You sent
it works now, F....
You sent
so sorry
John
John Hardy
ahhh was the key being intercepted?
You sent
yep. i play with APL with that weird keybeard
John
right! awesome
John
John Hardy
Ive never done anything with APL, a project for another day
You sent
too much to learn , ur skill level does my head in
You sent
lol
You sent
i like APL, has that roots feel
John
yes I like the idea that its all arrays based. I feel there is something cool about that for small languages
John
John Hardy
all the chars are weird but anyway
You sent
so true. did crt-p went made started dumping endless 5 group numners, lol
John
John Hardy
so is it working now
You sent
You sent
i hit reset to stop it
John
OK I need to prevent that
John
John Hardy
that's an underflow but it shouldn't print anything if the stack is like that
You sent
doing crt-p a few times is always ok, but if doing a row of ....... then crt-p again, bug
You sent
underflow?
You sent
nedagtive stack position?
You sent
negative
John
John Hardy
yes
You sent
so me putting a long row of ....................... is digging into the negatove range
John
John Hardy
so you pushed 5 numbers, printed stack, dot printed 7 numbers, print stack. The depth of the stack \D should have been negative and the test for negative numbers should have kicked in
You sent
im doing something eligal
John
yes try \D
John
1 2 3 \D
John
.
John
John Hardy
..... \D .
You sent
John
John Hardy
Yeah so \D pushed the depth of the stack on  the stack
You sent
what is \D not in manual
John
10 20 30 \D .
John
hmmm correct!
John
John Hardy
I'll put it in.
You sent
lol
You sent
John replied to you
Original message:
what is \D not in manual
John Hardy
good catch. it is now
You sent
wrong answer ?
You sent
shud be 5
You sent
5 deep
John
John Hardy
yeah but you did ....... first. I agree its the wrong answer
You sent
John
John Hardy
I was expecting a higher number so my test is failing
You sent
ok
You sent
needs work
John
John Hardy
Indeed, I have a few ideas, the \D should be returning a bigger negative number. I'll look into it
You sent
mint is fun
You sent
baby stuff for u sorry
John
not at all this has been a really interesting challenge
John
John Hardy
also the size constraint has been very tricky. im really pleased with what i managed to squeeze in. it's fairly decent. It's got arrays
You sent
i am stoked as well. its super excellent
John
but every modification usually involves shift routines around to fit
John
John Hardy
it's better than basic
You sent
agree
John
Mark Jelic remains unconvinced about it. he think its harder than assembly but I actually think is hard because he already knows this hard thing which took him years to learn and finds the simpler thing harder because its unfamiliar.
John
John Hardy
It's the difference between "easy" and "simple". Easy is the thing you already know. Simple is the thing with less complexity.
You sent
new stuff is exciting and the possiobilities, id never trade into simple
You sent
unless its "irreducible complexity"
John
John Hardy
simple can sometime be hard
You sent
i gues am avoide "lazy"
John
John Hardy
I'm a big fan of simple, it's harder to reduce complexity than it is to increase it
You sent
chalenge is good
John
John Hardy
Learning new concepts is harder but the end result can lead to greater simplicity. It's like mathematics where someone talks about the elegant simplicity of an unfamiliar concept. It takes work to get to simple
You sent
wow so true!
You sent
good point for ur opeening speech at the tec-1 conference
You sent
lol, the day will come
John
hehehe
John
John Hardy
we should do it!
You sent
there is a profound phlosphy in computer-dcience
You sent
wud be cool
You sent
250 old nerds
John
hehe
John
John Hardy
50 year old teenagers 😉
You sent
😆😆
You sent
am suprised the group hasnrt reacted fmore to mint
John
its why I still have to choose my words carefully when I talk about TE
John
I'm not
John
John Hardy
they are deeply conservative


frankly only a few are creative and they have taken to Mint, less than a handful
You sent
oh. ok we have to crank out some project to draw it in
John
yeah we have to be like the magazine
John
John Hardy
lots of projects, lots of repetition
You sent
exactly
John
John Hardy
it will get there but it needs perseverance. I want to go bigger with mint than this group but it needs a lot of work no matter what
You sent
i agree, its a big beakthru, i am sticking with it
You sent
so u can write mint code fast now
You sent
i have just strated
You sent
started
John
John Hardy
Yes it takes a while.

My advice is to forget other languages and think about it like assembly for an imaginary 16 bit cpu
You sent
a new opcode
John
Use lots of definitions and keep them short, like 30-40 chars long
John
each definition should only do one simple thing
John
it will be made up of groups of commands, use spaces to separate them when it makes sense
John
Use variables rather than a lot of stack juggling, you have a..z \a..\z
John
John Hardy
don't pass too many arguments in a definition, just 1 or 2, maximum 3. This is not C
John
John Hardy
so this is kind of like the advice that Chuck Moore gives. The beauty of MINT and Forth is that composition, in the mathematical / algebraical sense is easier than with other languages. You can make these short reusable pieces, test them thoroughly and then just join them together like legos
You sent
perfect
You sent
i got all those good  vibes
You sent
lego stacking
John
John Hardy
Yes I really like that. I think it's extremely powerful
You sent
had a thought is it possible the emulator is too slow and the code cant recover quick enought to execute properly? like a race condition between emulator and mint
You sent
so the errors are fake ?
John
no I think the errors are correct. the emulator will be in sync with the mint engine. it prints slowly though, so I/O is much slower than on real hardware. Mint without serial i/O is very fast, so great for hardware
John
John Hardy
I'll fix the errors. You've given me plenty to go on
You sent
ok welcome. ill try and make some real code within a week
John
excellent
John
btw anything you learn in Mint will help with Forth
John
John Hardy
although now I'm more interested in Mint than Forth 😉
You sent
😉
John
John Hardy
I'll be presenting Mint to the Forth2020 group in February
You sent
awsome with ken etc.
You sent
u did the heavy lifting
John
yes, and Craig if he can stay up that late. It's tough
John
It's been a great collaboration but they let me take over in the areas I wanted to take over
John
John Hardy
Craig's bit bang routines made it possible for the TEC-1. Eventually I hope to get USB working my original TEC-1 #1 but I still have some work to do on that. Hardware is not my strong suit these days 😉
You sent
we all pitch in a bit to make good. am going to bid u good nite. got a hard day tomorrow, thanks John for everything.
John
John Hardy
cheers Stephen and thanks again for helping me track down that issue. Chat again soon
You sent
12/22/21, 11:53 pm
John
John Hardy
I fixed that ctrl-P issue now I think
12/23/21, 11:03 am
You sent
HI , ok ill try soon. whats the max stack depth and per line entry depth ? how many characters can i send before CR? to test i suppose don't test outside of capability then its not an error. if a send a long string of ..... then maybe i am making an error.
John
John Hardy
John unsent a message
John
John Hardy
John unsent a message
John
John Hardy
There's ~128 slots on the stack. If you overload it you'll overwrite ROM. Not an issue for real hardware but maybe one for asm80 emulation.

No normal Mint program will use anything more than a two dozen slots.

The input buffer is 256 characters long. I don't currently have a limit check on that so don't go too long, it might overwrite memory. I'll see what I can to fix that
12/23/21, 11:30 am
You sent
thanks
12/24/21, 10:37 am
You sent
MINT V1.0                                                                       
                                                                                
> 22 33 44                                                                      
                                                                                
> => 00022 00033 00044                                                          
                                                                                
>                                                                               
                                                                                
> ...                                                                           
00044 00033 00022                                                               
> .                                                                             
00000                                                                           
>    
                                                                                
> =>                                                                            
                                                                                
> ...                                                                           
02174 00000 00000                                                               
>        
>  3 4 5                                                                        
                                                                                
> =>         (crtp stopped working)                                                                   
                                                                                
> ...                                                                           
00005 00004 00003                                                               
> ..                                                                            
00000 00000                                                                     
>   
> 4 5 6                                                                         
> \D .                                                                          
65532     (\D . stopped working)                                                                         
>
John
i think you are popping more than you are pushing
John
I think I might be able to put in some protection against that when in interactive mode
John
I dont check while running the program if you have popped too many, a check like that would slow things down, but in inactive mode I might check for a negative stack pointer and set it back to zero
John
John Hardy
in interactive mode*
You sent
You sent
the tally of pop/push does it matter ? so long as stck is cleared
John
it's an interesting issue because people are going to do this. They don't know the state of the stack pointer
John
John Hardy
it does but shouldn't
You sent
so how to manage the sp status ?
John
its a literal stack pointer so if you pop a lot then it could go below its starting state. It could be fixed with more pushes but I think it needs to be fixed for command lines use
John
\D.
John
65532 is the correct answer above (-1)
John
MINT doesn't automatically format numbers as signed so numbers about 32000 are actually negative numbers
John
John Hardy
I'll think more about this. when \D goes into negative territory, it's basically an error state for the command line. I think it should be reset to 0 in that case
You sent
ok
John
When running a MINT program though I won't check it, just make sure they match
John
Chuck Moore got around this in his later forths by making his stacks circular
John
John Hardy
so it didn't matter if pushes and pops were matched.
You sent
so then i hvnt found an error
John
But I don't think its too hard to match them in code
John
It's a sub-optimum solution 😉 "known behaviour"
John
John Hardy
Like typing too long on a line, I think this is a bug from the interactive use perspective. So I'll fix it
You sent
i only did 3 ...
You sent
not deep
John
it's potentially a pretty serious issue
John
John Hardy
anything that pops above the stack is not good
John
John Hardy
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
You sent
was hoping crt-p wud be rock solid as its a checking tool to see wer ur at
John
\D is
John
John Hardy
but you shouldn't have this issue. I'll reset the stack pointer to 0 if it goes negative while in interactive mode
You sent
John
John Hardy
The data stack grows down like the return stack. Pop too many data items and then push some and it starts to write into the RAM of the return stack (!) fortunately the return stack is pretty large so I don't think that's a big issue but you can see that interactive mode pushing and popping needs to be made more robust
You sent
yep
12/24/21, 3:04 pm
John
John Hardy
OK I put in an extra check to deal with popping the stack on the command line. 
If the stack pointer goes below the start of the stack it resets it to the start. It won't stop everything you might manage to do within a single line of text but it will do a better job of keeping MINT on the rails.
12/24/21, 8:20 pm
You sent
Merry Christmas John, blessings to you and your family.!
John
John Hardy
Same you Stephen. Hope you have a good one.
Fri 10:44 pm
You sent
happy new year. u made this year awsome.
John
John Hardy
Thanks Stephen. All the best to you and your family. Hopefully 2022 will be even better!
You sent
yay
John
John Hardy
😂
1:24 pm
You sent
HI, after doing >< or = the original parameters are removed from the stack. why? is that normal ?
You sent
You unsent a message
You sent
You unsent a message
You sent
'
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               

'
shouldn't the second answer be 0 10 ?
2:52 pm
John
John Hardy
Can you paste that again but put ``` on a line above and ``` on a line below? that way I can be certain I got the text right
John
John Hardy
is this the text?

10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
3:11 pm
John replied to you
Original message:
HI, after doing >< or = the original parameters are removed from the sta…
yes this is normal. every operation consumes its arguments. if you want to preserve the two values you should copy them
John
to copy one argument, you duplicate it with "
John
to copy two arguments is tricky but easy to do with %%
John
% means OVER ( a b -- a b a )
John
%% means ( a b -- a b a b )
John
John Hardy
So use %% before < > or = if you want to keep the values for a later calculation. Always assume that a command will eat its arguments
John replied to you
Original message:
'
10 5 /                                                                        
=> 00002 00000                                                                
' ' 5 10 /                                                                      
=> 00000 00005                                                               
…
5 10 /
=> 0 5
John
this is correct
John
how many times does 10 go into 5? 0
John
what is the remainder of the division 5/10? 5
John
John Hardy
(it's the numerator)
4:35 pm
You sent
if it goes in 0 then 10 is still left over ?
5:07 pm
John
No. It's a modulus of 10. It's the top part of the fraction
John
15 10 / 
=> 1 5
John
5/10 is 0 with 5 left over
John
John Hardy
10/10 is 1 with 0 left over
You sent
so "left over" is not the implied meaning, its modulus used
You sent
confusing
John
John Hardy
Modulus is the remainder. Same thing
You sent
so its not even left over, it was used
You sent
if the division was not able to run, then what keep 5
You sent
why keep...
John
John Hardy
This is integer division, you end up with fractions. 5/10 gives you zero but you know there's more than zero. You can't express it as an integer but you can express it as a fraction. You know the denominator already (it's 10). The remainder or modulus is the numerator. 

The answer is X whole numbers Y modulus.

X Y/10

In this case that's

O 5/10
John
John Hardy
Obviously 5/10 can be rationalised further to 1/2
You sent
ok i see
You sent
have to think whole numbers
John
That's the complexity of not having floating point. But you get very good precision for rational numbers
John
1/3 instead of 0.33333333333 etc
John
John Hardy
Irrational numbers like pi have to be approximated by fractions
You sent
so we lose precision
You sent
no rational for pi then
You sent
22/7 is not good enough
John
355/113 is a reasonable approximation. With bigger numbers on numerator and denominator you can get a higher and higher  degree of accuracy
John
Ultimately floating point is just a hack  like this
John
John Hardy
Everything is an integer in computing
You sent
this is very interesting, have to rethink lazy notion of floating and get back to integers
You sent
leaving things as integers is a method i havnt got muy head around yet. due to lack of programing, hehe
John
The Z80 doesn't have a coprocessor
John
Unlike modern CPUs
John
John Hardy
Yeah. You can implement floats in Mint but it's more work
You sent
when i get around to doing git/tec-scope i will have to think alot about fractions to figure out the coordinate system
You sent
stellaris can output co ords in serial io i hope to feed to the mint ap
You sent
to control the motors
You sent
or read the rotary encoder and go back the otherway
You sent
i have to see how stellaris does it, maybe they are fraction codes
5:50 pm
John
The alternative to ratios is fixed point arithmetic. The results need to be scaled
John
John Hardy
Floating point can also be done. Floating point is an integer part (mantissa) representing a number starting with 0.xxxxxxxx and an exponent part representing a power of 10 (or 2). It's the equivalent of scientific notation for large numbers.
You sent
gotchya, sorry about dum basic ques, shudnt load u with it.
John
To add two floating point numbers you have to scale them so they both have the same exponent and then add the mantissas. Ie to add 0.123x10^9 to 0.1111x10^10 you have to scale the first one to 0.0123x10^10 then add them.

0.0123x10^10 + 0.1111x10^10

=> 0.1234x10^10
John
No its all good. It comes up in forth discussions as well
John
John Hardy
In Forth there is usually a third stack just to handle floating point numbers
You sent

