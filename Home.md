Welcome to the tec-MINT wiki!


## chat log

Hey Stephen, I've been taking a bit with Sandor the one who wrote C code that code you were trying to understand a few months ago. I agree we need to bring it to the z80. It's much simpler than forth to implement
John
John Hardy
Talking
January 2
Jan 2, 2021, 12:03 PM
You sent
HNY John ! Thanks for agreeing, I went for it like a candy eyed child, compact, fast, sweet and most of all esoteric. For its code size, an experienced programmer could z80 it, in short time. Sandor is also Hungarian like me, though he is from the old world and I from Sydney, none the less we connected as friends. I found it hard to keep up with his knowledge in chats, but his humour and skill is up there.
January 2
Jan 2, 2021, 7:56 PM
John
John Hardy
Yes Sandor is good value. He kept sending me cryptic bits of code until I decided to start paying attention. It's a nice little language it's just interpreted not compiled so it's not really a forth but it shares a lot in common with it. Our actually works be hard to compile it so it could be made as fast as forth or faster with a bit of work. I think it might be a good candidate for programming the TEC-1 (although the serial io problem remains to be solved). That sample C code he sent is ridiculously compressed and stripped of any helpful variable names but the execution model it uses it incredibly simple because it only works with characters (with a few exceptions), this means that everything, commands, variables, user defined functions are just one character so they can be looked up in a table with 127 slots. This makes the reading from the input and the looking up of the routine to execute very simple. You device your own function with {X .... } And all that does is put the address of the body into the table so that when it sees X is just looks up that address. Because it's interpreted, it executes the source code, not any compiled code. Anyway I wouldn't bother trying to understand the code he gave you, you need an expanded and commented version. Brian linked to a stable sure with by someone else, he refactored the code so you might want to look at that. 

Meanwhile I have written a version of it in JavaScript called ts-stable which is on my GitHub. https://github.com/jhlagado/ts-stable

You can see a working version of it running here https://jhlagado.github.io/ts-stable/

I'll be working on some things related to this. I think a Z80 version once I've finished playing with JavaScript and C versions.
jhlagado/ts-stable
github.com
John
Any way I hope youve been having a great Christmas and New Year break. All the the best for 2021
John
John Hardy
Apologies about the typos, too much typing on the phone and not enough proof reading
You sent
wow thankyou John.
February 6
Feb 6, 2021, 11:45 PM
You sent
Hi i want to run your forth only in ram from 800-3000, 6 stacked 3k ram chips. what is the correct config for constants.z80 file ? si it all fits in there? thanks
You sent
2k ram chips*
You sent
i have tried but onsucessful
You sent
un
February 7
Feb 7, 2021, 1:42 AM
John
John Hardy
Hi Stephen I have a series of constants declared in a file. I guess it could be moved up into ram but there's still the serial communicated. Right now that's expecting a routine at 38h because of interrupt mode 1. Forth is written to start at 0 because that's where reset puts the PC but if you can jump to 800 then the code could be moved there. I can test all this but what about the interrupt vector problem? There are ways around then but interrupt mode 2 is fairly complicated
February 7
Feb 7, 2021, 9:40 PM
You sent
thanks John, Ill have to study on int modes. btw whats the way to find each code block for each forth word? was hoping to use them as subs in asm code am writing.
John
John Hardy
Each forth word has a label with its name on it. So the name usually follows the ascii chars in the word. Fur example add word is called PLUS the multiply is STAR etc 

it's easier to call machine code from Forth than the other way round. I can explain the way the forth engine works but that would probably be easier over a Zoom chat sometime. Basically you have two pointers HL and DE which point at the current and next instruction. You need to set it up right before you call a Forth word and getting back again. 

Also Forth has special uses for the BC and the IX registers. So my advice is for you to write your to level routines in Forth and only call into machine code routines when needed to speed them up.
You sent
June 1
Jun 1, 2021, 5:47 PM
John
John Hardy
Let me know if you need more help on Forth. When I implemented Firth I was still pretty much a beginner in the language. 

I'm currently working on an updated and I think better version of Forth to run on the Z80. The goal with a little help on the hardware side from Craig Jones is a practical Forth development system.
June 2
Jun 2, 2021, 8:12 AM
You sent
June 7
Jun 7, 2021, 12:04 PM
You sent
i looked at ur zeforth, compiles to 4.5k, wow almost fits.
June 7
Jun 7, 2021, 1:05 PM
John
it's coming along. I'm not sure what the size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. this will be a more complete Forth than Firth although I may mix more of the code between the two projects to get the right mix.
John
you should be able to read the zeforth more easily, this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor
John
it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them 😡)
John
I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable.
John
John Hardy
my plan is for a series of posts on how zeforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 but not until I've got it running on real hardware. Nothing abstract or simulated.
You sent
u are such an awesome man!! yes forth chat is needed in out group. when combined with a little hardware were off.  if we had a four command forth. ie read write run asm that concats between : ; i can throw projects into the group.
You sent
out our
John
John Hardy
yeah a Forth style assembler is really needed. they exist, normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. I need to think about that a bit more.
You sent
awsome. im all for this creative retro. analysis, splitting the z80 atom. all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. but ur right. it amazing how fancy the assembler syntax gets and its parallel forth universe buddy.
You sent
the 3 dimensional asm universe plus the firth macro dimention and worm hole concatenation.
You sent
the four command forth would be stripped firth and add asm inline? its like subtractive programmy?
You sent
i found out the other day the out() can out put three bytes simultaneously on data and addresses lines
June 7
Jun 7, 2021, 2:57 PM
John
John Hardy
yes that's one of those z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. 

One of the tedious things about assembly for the z80 is that it has over 700 instruction really do all that much. you could imagine a series of Forth compile time words that worked more like this

( add two numbers n n -- n )
: + C! add ;

or something. I need to think about this a bit more.
June 7
Jun 7, 2021, 3:31 PM
You sent
July 29
Jul 29, 2021, 8:44 PM
You sent
HI John. your my tech star. appreciate your devotion and quality of all your public communication. I struggle with that. Btw i saw your zedforth, wow its tiny. is it finished? ur reddit post was interesting with balancing out register use statistically. sydney lock down keeps me in front of the pc too much. Found a wiki on dynamic programming; seems so much like forth again. Efficient use of small powerful algorithm with efficient register use seem key to all this fun.
You sent
can see t states, seems ur aiming for very trim code.
July 29
Jul 29, 2021, 9:24 PM
John
John Hardy
Hi Stephen, ZedForth is tiny because it's mostly empty! It's under active development at the moment but it's really unfinished so don't infer too much from it just yet. I am writing this the "right way" this time but using Test Driven Development (TDD) strategies as much as possible. It would  be worth checking in every few days to see the progress of you're interested. Start by looking at TEST.Z80 and I'll be adding to our piece by piece.

For a more complete Forth take a look at stc-forth which I think you will find more understandable than Firth. It doesn't use weird macros and stc stands for subroutine threaded code which is a little less mystical than direct threaded Forths like camel forth. It's really just a bunch of subroutine calls.

After getting a fair way down the track I started thinking that these Forths I was building were not performant enough so I started to look closer at my design decisions and started comparing and measuring different execution strategies. I have now decided that trying to design the fastest Forth available for the z80 is a worthy goal. Forth is basically a compiler so I'm wanting it to generate a better quality of machine code that runs fast. I really hadn't been concentrating enough on this performance aspect until now. I'll be presenting something at this month's Forth 2020 meeting. I'll send you the video of its any good.

This is all part of a project that I'm doing with Craig Jones although he is probably running out of patience with me. ZedForth is my third attempt. I hope to get out of this cycle of writing and rewriting Forth! Eventually we will have a decent Forth so that people can stop running BASIC 🤮
You sent
wow well done. good things take time. have taken in all u have said. thanks.
August 9
Aug 9, 2021, 4:56 PM
You sent
hi John. is it time to test drive Zed yet?
John
Good question! 🙂 Still a week or two away. I've got most of the parts in place but right now it can only run tests, not the command line.
John
But it will be faster. You can see I've started a series of posts on the assembly language that is backing in.
John
backing it*
John
John Hardy
I'm preparing a talk for this week's forth 2020 zoom. I would have liked to have finished it of course. It just takes a while in assembler
You sent
cool. good things take time. i goofed up my 8.8.8 driver board
You sent
it so cool there is all this comp science going on.
John
What are you up to with that?
John
Yeah it's really happening. I see Ken made you an admin of Minimalist Computing as well.
John
John Hardy
I'm trying to just get more done in the programming side because I'm not really that deep into the hardware. Still needing to get a working Forth for the Southern Cross
You sent
i didnt know that. thanks Ken. the 8.8.8. driver 512 led control
John
Just checked again. Huh sorry. I thought I saw your name there. it was a mistake. I guess I was looking at the TEC group
John
John Hardy
And led cube? Ok
You sent
cube of fun. yes. will post soon
John
John Hardy
Awesome!
October 1
Oct 1, 2021, 7:42 PM
You sent
HI John, hope your well. As the forth zoom is coming up, i want to share this short email I sent to chuck just for ur privare viewing. 
I was naive to ask him, but green as i am i got a nice answer from Chuck. 

    >> email copy>> Love from down under


 
 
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
John
Ha awesome
John
John Hardy
And brilliant
You sent
well said, so well
John
John Hardy
I can imagine he is not at all interested in 8 bit systems. He's not even interested in standard Forth but his more recent dialect. Forth is really most comfortable on 16 bit and up (he designed it on a 16? bit minicomputer originally)
Never the less it's great that he replied.

After you coming along the the zoom next week?
You sent
yes i will come, i dont know how to participate in zoom have never used it, guess ill stay passive. have watched almost all the zoom episodes. so many nice ideas, using fpga is very interesting. but have not given up on 8 bit. as i get better over the years i hope i can contribute more than just tokens.
October 1
Oct 1, 2021, 8:29 PM
John
John Hardy
I'm happy to help you practice if you haven't used zoom before. 

You won't need to do anything but we often go around letting new people introduce themselves for a few minutes. Mark will be and maybe some others from the TEC group I don't know.

There will be two hours of presentations (I'm not sure what will happen this time because of Chuck) after that it's informal chatter but I know it will be very late by then (1am) 

8 bit is still good and let's face everything else builds on this foundation. I'm still working on my Zedforth version. It's progressing well but I've been given a big job at work which had consumed all my free time. Hopefully I'll have more time in a week or two.

I will continue documenting, something I started with Firth but you will have a better Forth to learn from with ZedForth. It should end up a lot faster too.
October 1
Oct 1, 2021, 8:54 PM
You sent
October 2
Oct 2, 2021, 1:11 PM
You sent
was looking at https://github.com/jhlagado/zedforth there is no main.z80 file
GitHub - jhlagado/zedforth
github.com
John
John Hardy
Yes it's not finished yet. The only way to run it is to run the tests. I'll create main once everything is in place. Still missing a lot of the interpreter.
John
John Hardy
This is Test Driven Development. Write a test for a piece of functionality which fails (because it doesn't exists yet) and then write as much of it as needed to make it pass. Then write another test... repeat.

It builds up code that this better tested and needs less debugging to get it working. I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). 

You can understand the tests. They are in files ending with .test.z80

_test

.... Some code you want to test here

_end

.... Some code that pushes values on the stack

_expect "error message if test fails"

The test runs and leaves some items on the stack. Calculates a checksum

The next bit pushes the values that the code is expected to leave on the stack. Calculates a checksum

If the two checksums don't match then abort and print the message.

Otherwise run the next test.
John
John Hardy
The checksums are a number that represents the values pushed on the stack and the number of items pushed.
You sent
thanks,will work thru these steps
John
John Hardy
Cool. Feel free to ask any questions you might have. The documentation is out of date.

The main thing is that the z80 stack is used for data (not addresses). The return stack is pointed to by BC' (the alternative BC). I use BC' DE' and HL' heavily for execution.

Meanwhile I use HL for the top of the data stack (saves unnecessary pushes and pops). IX, BC and DE are spare. I use IY as a fast way to jump.
You sent
October 9
Oct 9, 2021, 10:36 PM
You sent
Hi. Can get a quick prattle for zoom
You sent
Practice
John
John Hardy
Sure. Hold On a minute. I'll start a session
You sent
Tonight‘s meeting is not on the fourth 2020 site.?
John
yes it is
John
we can log in there or just start a Zoom now
John
John Hardy
https://workjam.zoom.us/j/3641823378
Join our Cloud HD Video Meeting
workjam.zoom.us
You sent
I put in the meeting ID and then asked me for a password
John
John Hardy
OK so the meeting password is Forth2020
October 9
Oct 9, 2021, 11:44 PM
John
John Hardy
zoom.forth2020.com
zoom.forth2020.com
zoom.forth2020.com
You sent
Says page not available
John
https://fh-wedel.zoom.us/j/92427635440?pwd=a2xUR0M0bk5ISDF3c1g1RTM3QVdkdz09
Join our Cloud HD Video Meeting
fh-wedel.zoom.us
John
John Hardy
try this one
October 10
Oct 10, 2021, 12:17 AM
John
John Hardy
Unfortunately we have the Dutch fig group making a mess. This will get better after the Dutch finish up
You sent
wow still it’s interesting lol. the french dude dropped some weird words
You sent
is very adhoc
John
John Hardy
Yes it's the trail end of the Dutch forth users group. We are overlapping with their meeting. I don't think it was such a great idea from the zoom point of view
You sent
You sent
is it like AI code.?
John
John Hardy
Probably not in this case. There are smarter ones
October 10
Oct 10, 2021, 9:57 AM
John
John Hardy
.I'm not sure how long you lasted. It was a bit of a trainwreck for the first two hours unfortunately but we did manage to get it into a proper q&a session eventually. I was a bit annoyed at the beginning tbh. there will be a video uploaded in a few days
October 10
Oct 10, 2021, 11:15 AM
You sent
October 10
Oct 10, 2021, 3:12 PM
John
https://youtu.be/zMfdef-nYGY
GA144 Powered by Lemonade-Bleach Battery
youtube.com
John
John Hardy
This is Chuck Moore's last Forth chip, the GA144. It's so low powered you can run it from a battery made with lemon juice and bleach.
You sent
Yesterday at 9:12 PM
Sun 9:12 PM
John
John Hardy
Hi Stephen!

Mint is going to rock the TEC-1. or at least I hope you'll like it.
It's very close to complete and should run on a classic TEC-1 even without a 6850 ACIA
Yesterday at 9:53 PM
Sun 9:53 PM
You sent
HI John, wow that's good news, rock it!! you guys work so quietly, i feel like no ones doing anything, but it's not true. HI compliments to you and the the teams doing all this. Will be splendid to read the details and i am behind any effort to spread the news.
John
John Hardy
Yeah we've been pretty quiet. I know Ken would have liked to post something but I told him to not make any announcements until we have video proof of it running on the TEC. 

Hopefully we can get people interested enough to try it. It's kind of a TEC-1 exclusive right now 😂 but obviously it can be made to work anywhere.
You sent
wow
John
John Hardy
It fits in just 2K and you can imagine how much squeezing I had to do to get it to fit! I think it's going to pretty fast and will run with Bit-banged io. Craig is working on that part of course.
You sent
is Ken in the picture?
You sent
great
John
John Hardy
Ken Boak not Ken Stone. I need to try to interest the other Ken first
You sent
yes of course. Again wow!
John
John Hardy
We are working on the documentation. https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md

Ken B did a great first draft but we are now working on better examples. I think this current document just shows you the basics of stack manipulation and arithmetic but now I've got Ken working on practical projects and the result is getting better.
GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com
John
John Hardy
My contention has always been you need to use the language in order to understand it.
You sent
yes examples and app and prac is the way
John
John Hardy
Yes otherwise you're just narrating a language specification.
John
John Hardy
The Mint language as you know started out as Ken's little language other but I've basically taken over the entire project and turned it into a very cut down Forth. I used my experience implementing Sandor's STABLE language to fix the original MINT but all the really good ideas come from my experience in writing Forth systems.
You sent
so a blend of 3 or more!!
You sent
roll ur own!!
John
Exactly
John
John Hardy
The result is pretty impressive. It even comes with a few things that Forth doesn't have out of the box  like arrays. It's a batteries included language
You sent
cool, have u been inspired by api style ?
John
John Hardy
APL?
You sent
oh yes apl
John
John Hardy
I confess I still need to study APL but I have been inspired by other array processing languages so it's easy to write, reduce, map and filter routines.
You sent
in good time, i have only done some basics tuts.
John
John Hardy
You can see how to reduce an array here https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md
GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com
You sent
oh yeah is see!
John
John Hardy
Yeah I feel APL has a passionate following like other unappreciated but powerful languages. I need to spend some time with it eventually
You sent
i have a copy of the apl 8080 source code
You sent
pre z80
You sent
off then net
John
John Hardy
Hmm ok I can read 8080 or at least I used to be able to! It's my first microprocessor
You sent
i want to bridge the analog computing gap as well, B Ulmann does great things.
You sent
this is exciting; have to match the projects to the new MINT and explore the project universe
John
John Hardy
You know Bernd wrote his own APL style forth language
You sent
yes i saw that somewhere
John
John Hardy
I feel this is the right combination you've been looking for. To be honest i think it's better than Forth at least as a the starting point. I still need to make it more powerful to handle bigger projects
You sent
yes agree, i hope it will grow and evolv
John
John Hardy
At this stage with the 2K limit I had to leave out some features. I'm working with Craig to then design it to work with 8K. Then 

I think it will be very capable. Even now there are parts of it that are written in Mint itself. The text line editor and the backspace handler is written in Mint 😅
You sent
so right now mint can do prog, drive and read ports etc ?
John
Yes
John
John Hardy
You can do anything that machine code can do including accessing all the TEC-1 hardware
You sent
lol super !!
You sent
so right now i cud burn a rom drp it in and bang to port
John
Yes
John
That might make exploration of hardware easier, even if you end up rewriting it in machine code after prototyping in mint
John
To output a byte to port one you go: #FF 1 \O
John
John Hardy
#FF is just hex notation. It could have been

255 1 \O
You sent
what bang port talks to the terminal
John
John Hardy
I'm not sure about that part. Craig has all the details. It seems pretty straightforward code though. Less than 200 bytes for bit banging. Even less for 6850
You sent
cool
John
I haven't studied it but I've seen it working
John
It requires a 4mhz crystal try be accurate
John
To be accurate*
John
And it talks at 4000 baud. You can go faster with the chip
John
John Hardy
4800 baud
You sent
ok
You sent
as long as u got the right baud crystal i think its just a divisor
John
John Hardy
Yes that's how it works I think. It's basically whatever Craig did on the original Southern Cross
You sent
ok
John
John Hardy
It doesn't use interrupts so it's more limited but it's amazing that it works as well as it does
You sent
4800 prob donst overhelm it
John
With an interrupt driven acia you can paste text into your terminal program and the TEC can receive it as fast as you can send it. With bit bang you paste with a delay in each character but it actually works just fine apart from that
John
John Hardy
So you can edit your program on your laptop and use cut and paste to get code sent to Mint
You sent
lol a delay, how do u insert a delay, must be a terminal feature
John
John Hardy
Yes it's in the terminal
You sent
terminal app is ?
You sent
putty ?
John
Not putty but it's a common one
John
It has term in the name, both Ken and Craig used it so I assume it's a common one for windows
John
John Hardy
I use one called Serial on the Mac
You sent
oh the old "Hyperterminal"
John
John Hardy
Maybe tera term? I'm guessing
You sent
ok thnaks opens sourse
John
https://ttssh2.osdn.jp/index.html.en
Tera Term - Terminal Emulator for Windows
ttssh2.osdn.jp
John
John Hardy
Yes anyway I can ask them.
You sent
ok
You sent
so ull make a post soon, break the big news?
John
John Hardy
Yes I wanted you to know first what's planned. I think we will have a ROM ready shortly so the plan is to announce in December. Sooner the better but Craig wants to get some issues fixed on his 6850 board.
You sent
ok sounds good, u lead well, rushing makes errors, thats my style lol.
You sent
yep tera term has insert delay found it
You sent
perfect
John
Yeah I want it to work. It has automated tests so I'm pretty confident it will work. It means I can refactor code without fear of breaking things without knowing it.
John
John Hardy
It already runs in asm80 of course. You could try it out there https://github.com/monsonite/MINT
GitHub - monsonite/MINT: A minimal interpreter in Z80 assembly for the RC2014 Micro
github.com
You sent
ok cool will try, '"refactor" just learnt something new, wow, that is a cool feature.
You sent
forth beaves like that
John
John Hardy
You just import the repo into asm80 and emulate the file TEC-1ROM10.z80
You sent
ok
John
John Hardy
Apparently the word was not used before the forth community coined the term in the 1980s. It's very mathematical of course but programming with a stack is very similar to doing algebra
You sent
John
John Hardy
It's a common term in software engineering
You sent
i see
John
John Hardy
Woohoo
You sent
is that answer right?
You sent
u drop 0000 in
John
John Hardy
Yes it is. 1 2 + .
You sent
so can see max value
John
I would have preferred to drop the leading zeros.
John
John Hardy
This is Ken's code. One day I'll fix it so it just shows 3 😉
You sent
no mater. whats the comannd to show all the words ?
John
John Hardy
No dictionary so it's just all the symbols plus many alt combinations
You sent
ok, rtfm. i like the leading 0s
John
To count to 100 

10(.)
John
They at least start aligned like hex numbers do
John
John Hardy
Stay
You sent
keep the featrue
John
John Hardy
With nearly nothing spare any improvements will have to wait
You sent
if its got all the core its enough
You sent
it concats like forth ?
John
John Hardy
The README has the whole language in a table
You sent
ok
John
John Hardy
Concats?
You sent
concatenate
John
John Hardy
Yes it's a concatenative language if that's what you mean. Reusable parts join together easily
You sent
!! yes
John
John Hardy
You declare a definition but can only use 26 upper case letters
You sent
for a tec1 this is already huge
John
:A hello World ;
John
John Hardy
Yes think of it like a zx81 basic but in 2k instead of 8k
You sent
wow
John
And faster I think
John
More like a Jupiter Ace but 2k
John
Did I mention it was 2k 😅
John
Also I think you will have an easier time reading and understand this code
John
John Hardy
It's way simpler to read (and frankly develop and debug) than Firth
You sent
😍😍
You sent
when u get used to it coding will be like a jazz session!!
John
If you define a few definitions you can list them by pressing crtl-L
John
You can edit an old definition with ctrl-E
John
It will ask you which letter to edit
John
John Hardy
You can use all the lower case letters as variables
You sent
!!
You sent
wow
John
Many commands are accessed by a \
John
John Hardy
You can see the state of the stack with ctrl-P
You sent
my next week will be MINT
You sent
have quik sacanded the readme, yes! is there anything undocumnted ?
You sent
secrets
John
John Hardy
Honestly Stephen I think any feedback you can give would be a big help
You sent
yesi will try
You sent
am a noob will stumble on somehting interesting
John
John Hardy
No I try to keep the README up to date. The documentation might lag a bit but it's pretty good
You sent
ok
John
Just allow some time to get it. The great thing is that you have these variables a..z to use so you don't need to do as much stack juggling as Forth
John
John Hardy
A secret (less documented) is that you actually have \a..\z to use as well so that's 52 variables
You sent
= 16 bit comparison EQ

16-bit comparison GT

Logical Operators:
You sent
John
John Hardy
Ok that's a mark down error it should be >
You sent
John
In markdown you need to escape > as \> otherwise it treats it like an indentation
John
John Hardy
I'll fix that
You sent
You sent
is the /a.. worth putting in ?
You sent
\a...
John
John Hardy
I think you can read the readme as a raw text file inside the editor of ASM80
You sent
yes
John
John Hardy
I will definitely mention those. They're only a week old so I guess I didn't think about adding them
You sent
ok.. dont understand this part
You sent
User Definitions
Symbol	Description	Effect
:č	define a new word DEF	
;	end of user definition END	
?č	get the address of the def	-- adr
NOTE: "č" is an uppercase letter immediately following opcode which is the name of the definition
You sent
the carrot
John
Ok I used a symbol to mark a character following

:A ....... ;
John
John Hardy
I could have said

:<char>...........;
You sent
ur own char u choos, insert ok  right
You sent
and this ? ,," immediately following opcode"
John
Yes any uppercase character
John
?<char> returns the address of the definition
John
So ?A returns the address of definition A
John
John Hardy
You can run the definition by using \G
You sent
John
John Hardy
?A\G would do the same thing as simply A
You sent
You unsent a message
John
Yeah I think the wording needs correction.
John
John Hardy
I use the word opcode but there are user defined definitions and built in operations. They are both a single character
You sent
yes
You sent
i trigger on opcode as z80 , its mintcoe
You sent
You unsent a message
You sent
mintcode
John
Ok good point
John
John Hardy
I'll probably call them operations
You sent
sorry its trival, am a noob
John
But getting the language right is certainly an issue. No I appreciate it. This is exactly the time to all questions. Better now than once you've learned and memorised ask the WTFs 😂
John
Typos 😭
John
John Hardy
Ask the questions now etc
You sent
yes
John
Because everyone at this stage is a newb. There's a lot that will be familiar but the syntax is new.
John
" means duplicate the top of the stack
John
Why? Because there are two ticks side by side
John
In forth that's DUP
John
' means drop the top of the stack. Why because it's a single tick by itself
John
John Hardy
That's DROP in forth
You sent
its all byte size, so u have to choose very effcient syntax, that is refreshing, theres just enough character to cover the range
John
John Hardy
Yeah most are ok once you've learned them. They make sense like & | ^ ~ for. AND OR XOR INVERT
You sent
John
John Hardy
There is a weird one that I will blame Ken for 😂 { means shift left and } means shift right
You sent
[{( oof
John
You get used to it. Most things are learned quickly
John
(....) is a loop
John
You put a number at the start
John
John Hardy
But a loop that goes only once it's like an IF THEN
You sent
i think need mini example of each operation in readme unless its already there
John
So if the number is 0 that's considered false and the (...) Won't run. If it's 1 it's considered true and runs once
John
Read the documentation I linked to earlier https://github.com/monsonite/MINT-Documentation/blob/main/All_Chapters.md
GitHub - monsonite/MINT-Documentation: Markdown documentation for MINT
github.com
John
John Hardy
The README is a very brief summary the documentation is like 9 chapters so far
You sent
oh never saw this
John
John Hardy
Yes I guess I flooded you with links 😉
You sent
You sent
yes meat!
John
This is like a tutorial. I think it's good, Ken did all the work. I just think it only scratches the surface of what you can do with Mint so we are working on much deeper examples than the see here
John
John Hardy
Than you can see here
You sent
well done. dumb ques in mint bug free ?
John
I think so but it's not very tolerant of user errors right now so it can crash
John
John Hardy
For example you can crash it with a ; if there's not a matching :
You sent
catching errors takes space so not needed if u know what ur ding
John
John Hardy
But I don't think the are actual bugs. That's what my tests are for
You sent
maybe write a program in mint to checj ur mint program lol
John
I would like to make things nicer. Crashes are not good
John
John Hardy
Mint Lint
You sent
code lint to check mint lol
You sent
yeah!
You sent
wundt be hard to do
You sent
like spell checker
John
I think I will have space after I optimise the code. But I'm resisting the urge to rewrite it from scratch right now. Too many Forth rewrites...I need to release version 1.0 before looking at that
John
John Hardy
True id like to write most utilities in Mint
You sent
agree!!
John
You will see a file there test.z80 it has a lot of tests
John
John Hardy
You can learn Mint but looking at it BUT unfortunately the assembler forces me to write \ as \\ so you need to remove the second \ before typing the code onto the MINT command line
You sent
ok
John
So you can do an array of 16 bit values by simply typing [ 1 2 3 ] Mint will allocate the array and return a pointer to it on the stack and the length
John
You can declare a byte array by doing \[ 1 2 3 ] and it returns the address and length in bytes
John
John Hardy
That's pretty powerful for a simple language. I want to do strings as well but ran out of room. Next version
You sent
John
But you can print strings of text by typing hello
John
That's the backtick ` not '
John
John Hardy
So anyway that's a lot to take in right now. Do feel free to ask me any questions, I'd appreciate any time you put into it.
You sent
thanks John.. ill help/ques what i can, signing off, good nite
John
John Hardy
Thanks Stephen. Have a good night