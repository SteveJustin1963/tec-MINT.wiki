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

## SJ and CJ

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


11dec2021 
SJ and JH

56000 44 / .
00032
.
01272

hi what is the 32 ?
You sent
John
John Hardy
I'm not sure if it's documented well but it's the remainder, 56000 modulo 44
You sent
ok'
4:25 PM
John
Sorry I meant to type more and got distracted. So the / is really "/ mod" and it returns two values. If you just want the whole number division you drop the modulus part.

56000 44 / '
John
If you want just the modulus you swap the results and drop the division part

56000 44 / $'
John
This means that every division is basically a fraction 

56000 / 44 = 1272 32/44
John
No floating point arithmetic but no loss of accuracy either.
John
John Hardy
(apart from 16 bit accuracy)
5:51 PM

16 dec 2001
sj and jh


11:25 AM
You sent
HI John sorry to distrub in day time, quick ques, is it time to burn a rom from got/mint and try in tec1-d ?
You sent
git/mint
John
Hi Stephen, it's a little early because Chris is still working on the low level routines and hasn't merged them back to the main repo yet.
I think the place to look right now is https://github.com/crsjones/MINT where there is working code for the TEC-1F

GitHub - crsjones/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
John
You'll need a bit banged serial connected to the TEC-1D, you can probably then run Chris's serial monitor. Once that is going Mint should drop in just fine
John
John Hardy
We will be making a release shortly with everything in one place
You sent
thanks for answer. sorry to bug in the day
John
John Hardy
No problem at all. Text any time. I'll reply when I'm able to
9:51 PM
John
John Hardy
Hi Stephen, we have put a fork of Mint and the Mint documentation into the tec1group. This will be the place where all the tec1 specifics will be made available in the next few days https://github.com/tec1group/MINT and https://github.com/tec1group/MINT-Documentation. You can see an example of creating a counter on the tec1 displays here https://github.com/tec1group/MINT-Documentation/blob/main/counter.md

GitHub - tec1group/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
You sent
excellent, well done!!!
You sent
am in ur debt
John
It's shaping up to be pretty good. I'm pretty happy with it.
John
John Hardy
We measured some rough speeds, Mint is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see
You sent
so for a 4 mhz clock is that like 40khz ? can a ratio be estimated ?
John
like a 400 MHz clock
John
John Hardy
like a
You sent
?
John
we need to come up with more representative programs in native and mint to get a fair comparison, right now we are just doing raw loops with noting in them
John
John Hardy
On a 4Mhz Z80 run Mint, it would be a 10th of the speed of native, that's a guess, so that means it would act like a native z80 running at 400 KHz
You sent
wow thats fast, i am cracking to code on it
John
John Hardy
Given that the original tec-1 ran at like 100Khz and Mon-1 expects that to do the music, I think we have enough speed. 😉 I was worried about this for a while but it seems pretty good. I need to give it more realistic benchmarks though, ones with calculations before I make too many claims.
John
Yeah take a look at this example because it uses a number of Mint concepts, you can use the documentation https://github.com/tec1group/MINT-Documentation/blob/main/counter.md for more explanations or just ask me

GitHub - tec1group/MINT-Documentation: Markdown documentation for MINT
github.com
John
John Hardy
documentation: https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md

GitHub - tec1group/MINT-Documentation: Markdown documentation for MINT
github.com
You sent
You sent
speed monster
John
I really don't know why BASIC was the only option back in the 1980s
There was one Forth based Sinclair clone but not much else
John
John Hardy
These days its all MicroPython but thats slow too on small machines
You sent
maybe the change was so radical, forth can look off world to the lazy eye. it's a good ques. maybe the syntax put pll off. i think its super good
You sent
or the lack of higherlevel maths
John
John Hardy
Yeah it's probably fell between the stools, neither machine code nor high level language. The target for Mint is for machine code programmers who want to prototype quickly. The interactivity and no assembler or compiler is the main selling point. But you still need to understand bits, bytes, memory and ports
You sent
its perfect 😍
You sent
i want to write a sine function
John
John Hardy
I think you'll find it useful
You sent
or log or roots
You sent
yay!
John
John Hardy
Ok let me assist you because there's probably a lot to learn for both of us.
You sent
sure
You sent
pls
John
The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. Also I though Mint is easier to use than Forth. Anything you learn in Mint can be applied to Forth however
John
John Hardy
The best thing is there are lots of global variables available so you can get away with less stack juggling
You sent
i thought of that so many variables and forth is just a stack. perhaps a first step is take all the regular forth words and line up to mint, then write mint code to bridge all the gaps them build up from there; to evolv a libry
John
John Hardy
Yes. I mean you can create variables in Forth but I find variables easier especially while learning and still trying things out.
You sent
the var will be like basic is
John
The system is still limited though, keep in mind it's a 2K language but we can explore how to work with those limitations and to expand and improve them
John
Yes like BASIC
John
John Hardy
Tiny basic, the smallest basic is 4k
You sent
can i ask, as u code in mint, its filling the 2k ram, if i add more ram i can gorw the code
John
John Hardy
Yes
You sent
cool
You sent
i was worried it was like ramless, just rom, but thats just wrong
You sent
i shud look at the asm and understand it
John
No it uses a heap, you don't always have the use the variables. You can create arrays of any length in memory
John
John Hardy
Yeah a big part of introducing Mint to the TEC-1 group should be the explain how the ROM works
You sent
yes
You sent
trampoline seemed new
John
John Hardy
That's a definite speed feature I learned from Australian forther Peter Jackaki. It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double
You sent
cool
John
But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page (hence the"trampoline" which is Ken's term he learned from the Gigatron guys)
John
John Hardy
So you put you primitives in that first page and jump out for the longer routines
You sent
whats that about pages, is it the jmp is limited 255
You sent
oh to stayin range
John
John Hardy
A byte gives you one in 256 bytes to jump to. You can put a routine right there or a jump. Short really common routines are inlined in the 256 bytes but you can't fit everything in there
You sent
got it
John
John Hardy
So all the classics are there like dup, drop, swap etc
You sent
so the classic toggle a led, what wud the mint code look like ?
John
John Hardy
If it's on say port 2, bit 1

1 2\O 0 2\O
You sent
wow simple
John
2\I reads the port and puts the result in the stack
John
John Hardy
\I and \O are examples of \ commands, that's how I expanded the vocabulary from tiny languages like STABLE and made it more capable like Forth
You sent
cool.. so we can make code example retro spectivly to all past code examples issues TE10-16
You sent
nice
John
John Hardy
Yes exactly
You sent
i think revisiting all past asm code proj shud be converted to mint, that will prov how good it is
John
I think they would make good examples.

A flashing LED might need a delay so maybe 😃 1000() ;
John
John Hardy
Oh man
You sent
lol
John
I meant : D
John
John Hardy
That's a hassle, I hate emoticons now
You sent
and take code expls from basic and convert to mint, or from fortran, or from python
John
There are some advanced examples.
John
John Hardy
I implemented map, reduce and filter over arrays
You sent
there is a text book on scientifc forth, thats worth conversion to mint as well
You sent
i still dont undrsnd arrays, i know in math but not sure in cpde
You sent
code
John
I'll demonstrate. There is a lot of power in arrays
John
Don't worry about understanding this yet. Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md

GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com
John
John Hardy
It shows how you can do a bunch of different actions with little code
You sent
ok cool
You sent
thanks for the chat sorry i am not a top programmer.
John
I hope you find this useful. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. So Mint is not meant to be advanced. Hopefully we can improve it to make it more useful.
John
I think Craig is enjoying playing with it with his hardware so I think it may work out good for a few people who like to make things. I'm not expecting it to be a good success outside of say three or four people in the group.
John
John Hardy
Any way I'd say your interest in forth on the TEC-1 was a big part of the reason why Mint exists
You sent
really? yes i am manic for it. lol. what wud it take to get our 250 member to say wow, and get involved? have do find some outstanding project to put it in.
John
John Hardy
Yes for sure. I had you in mind as my target  🎯 😉audience

Yeah we have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it I think
You sent
super
John
It's a lot easier for people to make hardware than to write software. There are some exceptions like Brian but most are hardware first people
John
John Hardy
You can embed Mint in your machine code very easily too
You sent
thats interests me, is there an exaple ?
John
Like this

CALL enter
.cstr "Hello World"
JP (IY)
John
John Hardy
You need Mint to be in memory but then you can have your own code in rom too
You sent
so call mint from asm, as well as call asm form mint
John
zzzz prints zzzz in Mint
John
Yes to call ASM from Mint

You could load some code in an array

\[ #c3 00 00 c9 ] \X
John
That's just one way but \X executes machine code
John
John Hardy
I'll need to check but RET returns you to Mint
You sent
wow
John
So you will find some Mint code inside the ROM
John
John Hardy
I handled a few things like printing the stack and driving the backspace key using Mint code
You sent
i see, i saw that in asm
You sent
is the ? suposed to list the words or something
You sent
or i got it wrong
John
John Hardy
Ctrl-L lists the words
You sent
ah
John
John Hardy
You use ? To get the address of a definition

:A 100 . ;
?A gets you the address of this definition

?A \G  would run the Mint code at this address
\G executes Mint code
\X executes machine code
You sent
thx
John
There's a lot there and the documentation is still a bit basic. Check the README for a brief explanation of all the commands
John
John Hardy
But it's only 2K so you'll learn a lot just from reading the source
You sent
You sent
i dont want to wear u out john, u are very helpful and explain things perfect
John
John Hardy
No trouble at all. Of course I like try talk about this stuff! I'll give you time to try stuff out. I don't want to overwhelm you with too much information. But please don't hesitate to ask me any time. I can always respond when I'm free to. I'm keen to hear what you think about it.
You sent
ok will do, thanks john.
John
John Hardy
Cheers Stephen. Chat again soon.
You sent
thanks an cheers, 69
You sent
69 is radio code
John
John Hardy
10-4
You sent
oh thats it 104
You sent
or 67
You sent
not sure
John
John Hardy
I haven't thought much about those stuff before the TEC-1! I used to have a CB radio
You sent
oh its 73 i googleed it
You sent
cb ahhh memories
You sent
these will be a radio project for the tec1. am cooking one
John
John Hardy
Yeah that was the internet before the internet. Very local, very noisy, but kind of cool for a while. I got into Z80s around that time
You sent
there
John
John Hardy
Ok that sounds interesting. You always have things on the go
You sent
when i bottom out with lack of skill um a coma running to ya
John
John Hardy
Well definitely do it. We'll solve it in Mint
You sent
John
John Hardy
Ok bye for now
You sent
bye 73
Write to John Hardy
Aa

