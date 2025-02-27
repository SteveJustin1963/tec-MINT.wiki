# stuff
- https://github.com/jhlagado/www.colorforth.com
- https://github.com/jhlagado/firth
- https://github.com/jhlagado/siena
- https://github.com/jhlagado/menta
- https://github.com/jhlagado/minto
- https://github.com/jhlagado/sectorforth
- https://github.com/jhlagado/zedforth
- https://github.com/jhlagado/MINTY
- https://github.com/jhlagado/monty
- https://github.com/jhlagado/Mindy
- https://github.com/SteveJustin1963/MINTX
- https://github.com/SteveJustin1963/Tec-TACIT
- https://github.com/monsonite/MINT
- https://github.com/monsonite/SIMPL
- https://github.com/monsonite/MINT-Documentation
- https://github.com/tec1group/MINT-cookbook
- chat https://github.com/SteveJustin1963/tec-MINT/wiki
- Help file   https://docs.google.com/spreadsheets/d/1uoJT1DG8Mu-oMqlK1f7USof6CF3R0vvWduXqJm4WmjY/edit#gid=0
- https://github.com/SteveJustin1963/tec-scope and 
- https://github.com/SteveJustin1963/tec-MINT/tree/main/code


## Iterate
- new monitor
- compiler for standalone 
- talk to all standard HW addons
- build new projects
- future : https://github.com/SteveJustin1963/tec-MINT/blob/main/docs/history.md


# General chat about MINT summary
 

## Adding PS2 Keyboard and Screen to TEC-1D
- Requires both hardware and software modifications.
- Suggested expert: Ben Grimmet, known for TEC-1 peripherals.
- TEC-1 is minimalist, making it challenging but worthwhile.
- Community discussions and collaboration are recommended.

## Opening TEC1DV3 File
- Files are in Protel Autotrax format.
- No schematic file available.
- It's a functional ""jumping-off point"" identical to TEC1D. 

## ASM80 Issues and Debugging
- ASM80 is recommended for Z80 assembly code.
- Windows users may face compatibility issues due to line ending formats.
- Suggested using Linux for compatibility.
- Debugging involves handling emulator configurations (e.g., `.engine mycomputer`).

## Running Firth on TEC-1
- Firth is a custom Forth implementation for TEC-1.
- TESTMODE settings: `0` for interactive mode, `1` for unit tests.
- Serial input and UART support are key for functionality.
- Feature requests like listing Forth words and handling new commands (e.g., `/`).

## Future Developments and Community Contributions
- Focus on improving TEC-1 ease of programming.
- Collaborative efforts like a TEC-1 Facebook group or GitHub project suggested.
- Hardware plans include adding UART, 9511 math chip, and expanding RAM stack.
- Support for Forth-driven projects like telescope control and serial communication.

## Personal Reflections and History
- TEC-1's history rooted in collaboration between key contributors.
- Efforts to balance historical credit and promote new developments.
- Nostalgic and educational interest in enhancing TEC-1 with modern ideas.

## Documentation and Learning
- Comprehensive README and flowcharts requested for Firth.
- Incremental and bootstrapped approach to Forth implementation.
- Strong emphasis on community-driven learning and experimentation."

## Development of Firth for TEC-1
- `/` command and unsigned integer division (`U/MOD`) are incomplete; `/` is case-sensitive.
- Firth aligns with Forth standards, which are mostly uppercase.
- Upcoming improvements: debugger and enhanced editor for easier programming.
- Plans to create a detailed manual explaining code, features, and usage.

## Community Contributions and Interaction
- User suggestions and collaboration encouraged via GitHub tools (issues, comments).
- Manual progress reported at 50%, aiming to assist with understanding and implementation.
- TEC-1 compatibility is a key goal, with interest from Ken and the community.

## GitHub Integration and Documentation
- GitHub adopted for collaboration and hosting Firth-related projects.
- Markdown (`.md`) files suggested for documentation with text and images.
- Assistance offered for creating visually appealing `.md` files.

## Miscellaneous Updates
- User noted progress and community inspiration from ongoing Firth development.
- Historical ""Wicked TEC-1"" site moved to GitHub due to domain changes.
- User made a payment to support the Firth manual development, against John’s initial hesitation to accept."


## Markdown and Documentation
- **Editing Tools:** Visual Studio Code recommended for editing Markdown (`.md`) files.
- **Markdown Overview:** Lightweight format auto-converts to HTML on GitHub.
- **Resources:** GitHub's Markdown guide and cheatsheet shared.
- **Advice:** Use VS Code's preview feature to view live formatted output.

## Firth Development
- **Differences:** `word` is more versatile than `token`, allowing parsing until any specified character.
- **Current Features:** Improved handling for strings (`s""""`) and more advanced Forth-like features planned.
- **Base Change in Forth:** Users can set numeric base to hex, binary, or even unconventional bases like pental (base 5).
- **Community Interaction:** Manual updates in progress; feedback integrated into Firth development.

## Collaboration and Ethics
- **Generosity:** Payment received by John was donated to bushfire and wildlife appeals.
- **Interaction:** GitHub repo provided for collaboration and issue tracking.
- **Ethical Stance:** John's dedication to open-source principles and community collaboration highlighted.

## TEC-APUS and AM9511 Testing
- **Test Code:** Example assembly code shared for TEC-APUS to test the AM9511 Arithmetic Processor Unit.
- **Interrupt and Polling:** Explained two approaches: using interrupt via `END` pin or polling `STATUS_PORT`.
- **Resources:** Datasheets and IEEE documentation used for reference.
- **Ports:** Suggested using `$10`, `$11`, and `$12` for data, command, and status ports, respectively.

## Community Contributions
- **Manual Writing:** Focused on making Forth easier to learn and program.
- **String Parsing Enhancements:** Developed to align with standard Forth while exploring advanced features.
- **Example Code:** Shared simple Forth examples like `: double DUP + ;` and discussed wrapping hexadecimal values. 

## Personal Insights and Humor
- **Firth's Evolution:** Described as an evolving bootstrap system.
- **Collaborative Impact:** Community engagement encouraged, aligning with TEC-1’s historical collaborative spirit.
- **Amusing Reflections:** Shared light-hearted comments about obscure bases and abacus analogies."


## Markdown and Documentation
- **Markdown Tools:** Suggested Visual Studio Code for Markdown editing with live preview.
- **Learning Resources:** GitHub guides and cheatsheets shared for mastering Markdown syntax.

## Firth Development
- **Current Focus:** Improving Forth system; targeting TEC-1 compatibility.
- **Features:** Handles stack operations (`OVER`, `DUP`), integer math, and primitives for customization.
- **Challenges:** Adapting Firth to fit TEC-1’s limited ROM space; needs 4-8K ROM.
- **Progress:** Firth occupies around 6K currently; could act as both Forth interpreter and monitor.

## Hardware Development for TEC-1
- **TEC-APUS Prototype:** User working on hardware modifications to support 6850 serial I/O and AM9511 math chip.
- **ROM Replacement:** Proposed rearranging memory to add a monitor at lower addresses and Firth in higher ROM space.
- **Hardware Testing:** Needs simple Z80 assembly programs to validate circuits and serial communication.

## Learning and Collaboration
- **Understanding Firth Code:** Focus on directives (`DW`, `LIT`, `STORE`) and stack diagrams.
- **Advanced Learning:** Suggested studying straightforward Z80 code, macros, and other Forth systems like GForth or SwiftForth.
- **Community Growth:** Encouraging engagement from Z80 enthusiasts; sees potential in moving beyond BASIC.

## Resources and Recommendations
- **Key References:** Provided links to Forth word lists, hardware diagrams, and datasheets for AM9511 and 6850.
- **Tools:** Recommended Grant Searle’s wiring for serial I/O and leveraging his BASIC configuration for hardware testing.
- **Future Plans:** Developing a simple monitor or BIOS for TEC-1 to act as an interface layer for Firth.

## Challenges and Aspirations
- **Debugging Firth:** Ensuring correctness of commands like `/` and improving directives for memory management.
- **Hardware Integration:** Adapting Firth for TEC-1’s hardware constraints and testing real-time operation.
- **Long-Term Vision:** Combining TEC-1’s nostalgic appeal with modern functionality and fostering a supportive DIY community."


## Community Engagement
- Stephen's enthusiasm for retrocomputing and Forth led to the creation of an active group for 8-bit enthusiasts.
- Members are encouraged to share projects, modifications, and ideas.
- Focus on making retrocomputing accessible and engaging, particularly for educational purposes in schools.

## Firth Development
- **Testing Progress:** Ongoing refinement and debugging, such as `TESTMODE` adjustments.
- **Features:** Core features occupy 3K, with extras and experimental features extending to 6K.
- **Compatibility:** Plans for adapting Firth to TEC-1 include ROM replacement and managing interrupts.
- **Goals:** Achieving simplicity, extensibility, and community-driven growth.

## TEC-1 Hardware Development
- **Multi-Expansion Slots:** Discussion around creating a TEC-1 board with RC2014-compatible sockets.
- **APUS Project:** Integration of AM9511 and 6850 chips into TEC-1, with Grant Searle’s designs as a reference.
- **Interrupts and Testing:** Exploring Z80 interrupt modes for efficient multitasking. Hello World programs suggested for initial hardware validation.
- **Clock Stability:** Upgrading to a 4MHz crystal oscillator for reliable operation.

## Philosophical Insights
- **Retrocomputing as Art:** Acknowledgment that retrocomputing is not purely practical but a creative and nostalgic endeavor.
- **Stephen's Vision:** Rewriting old projects in Forth, reaching educational audiences, and exploring new concepts like a ""buffered ring register.""
- **Blending Old and New:** Discussions on leveraging modern tools like WebAssembly to extend retrocomputing capabilities.

## Practical Advice and Collaboration
- **Simplified Designs:** Emphasis on simplicity to facilitate learning and broader community contributions.
- **Testing and Debugging:** Step-by-step approach to integrating hardware and software, with frequent validation points.
- **Community Impact:** Encouraging collaboration through open-source projects, transparent reporting, and shared knowledge on GitHub.

## Future Directions
- **Forth for the Web:** Exploring Forth implementations on modern platforms like WebAssembly.
- **Educational Outreach:** Utilizing retrocomputing to teach foundational concepts in technology and programming.
- **Enhanced TEC-1 Capabilities:** Adapting hardware and software for new projects, including math coprocessors and advanced I/O handling."

## Forth Features and Commands
- **Comma `,`:** Compiles the number on the top of the stack into the word's definition. Useful for defining arrays (e.g., `1 , 2 , 3 ,`).
- **Dot `.`:** Prints the number on the top of the stack. Base can be changed using `hex`, `decimal`, or `16 base !`.
- **String Output `.""`**: Prints a string until the closing `""`.

## Ongoing Projects
- **SerMon:** A monitor program designed to fit in 2K, combining memory dump, file load, and basic Forth dictionary.
- **Firth:** Modular design:
  - Core (~3K): Minimum operational words.
  - Extras (~5K): Additional standard words.
  - Experimental (~6K): Non-standard extended features.
- **Hardware Testing:** Recommendations to use simpler programs for initial hardware validation before running Firth.

## TEC-1 Adaptations
- **Memory Map Adjustments:** Firth requires at least 6K ROM space, and memory configuration needs adjusting for TEC-1.
- **Testing Serial I/O:** Using MC6850 based on Grant Searle’s design; simpler echo program suggested for initial tests.
- **Interrupts:** $38 (INT) for serial communication; considerations for sharing interrupts among devices.
- **Bin File Creation:** ASM80 can produce `.bin` files for testing on real hardware.

## Collaboration and Community
- **Active Forums:** Group discussions cover a range of TEC-1 modifications and 8-bit computing ideas.
- **Open Source Sharing:** GitHub repos for Firth, SerMon, and TEC-APUS encourage contributions and experimentation.
- **Educational Outreach:** Plans to use Forth and retrocomputing as a teaching tool in schools.

## Philosophical and Practical Reflections
- **Retrocomputing's Value:** Blending old and new technologies offers insights and a creative outlet.
- **Tools and Knowledge:** The simplicity of Forth helps abstract complexity, even in constrained systems.
- **Learning Path:** Starting with simpler tasks like testing serial communication helps build towards more complex implementations like Firth.

## Next Steps
1. **Test Serial Communication:** Use the `echo-Z80` program to validate 6850 setup.
2. **Verify Memory Map:** Ensure correct ROM and RAM configurations for running Firth.
3. **Integrate and Iterate:** Incrementally test and refine Firth's functionality on TEC-1 hardware."

## General Observations on Z80 and MINT
- **ChatGPT's Limitations:** It assists with programming but relies on well-defined prompts; complex tasks are often easier to program manually.
- **Z80 Status:** Considered obsolete for mainstream use but still holds value in retrocomputing and niche applications.
- **MINT Constraints:** Its design is highly constrained, making it suitable for limited use cases.
- **Future Focus:** Transitioning efforts towards more modern platforms like ESP32 and advanced microchips, especially for applications like wearables.

## Recent Activity and Projects
- **Floating Point Library:** Recently revisited after a break.
- **Limited Availability:** Personal commitments and travel reduced coding activity in recent weeks.
- **MINT Successor:** Current focus is shifting to a new project that builds upon MINT's foundation.

## Reflections on Progress
- Z80 and MINT are seen as stepping stones, with a broader focus on exploring lightweight, modern computing solutions.
- Interest remains in small scripting languages, but the goal is to balance simplicity with modern hardware capabilities."




# PL-230 USB to Serial Bridge Controller

![image](https://user-images.githubusercontent.com/58069246/216931385-7c14f5cc-74fb-42ab-b946-4547bc9eb3cd.png)

![image](https://user-images.githubusercontent.com/58069246/216930695-dfb40fdd-ad66-4d15-afe1-1513aa5bae69.png)

![image](https://user-images.githubusercontent.com/58069246/216931261-58043ea1-3b5d-452d-ad19-9cbc28868098.png)

- https://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41
- https://www.prolific.com.tw/US/index.aspx



# 2021 John Hardy

1. Communication with Sandor:
   - I have been engaged in ongoing discussions with Sandor, the author of the C code.

2. Transition to z80:
   - Simplicity of implementation: I concur with your assessment that migrating the code to the z80 platform is a favorable choice in terms of implementation effort.
   - Advantages over Forth: Based on my evaluation, the z80 implementation appears to offer a simpler development path compared to Forth, which we may have considered as an alternative.

3. Growing Interest in the Code:
   - Cryptic code snippets: Initially, Sandor shared enigmatic code fragments, but I have started devoting more attention to deciphering their meaning.
   - Increasing curiosity: This signifies my heightened interest in comprehending the code and exploring its potential implications.

4. Language Characteristics:
   - Interpreted language: The code is written in an interpreted language, as opposed to being compiled into machine code.
   - Similarities to Forth: Although not explicitly stated, the language exhibits substantial similarities to Forth, a stack-based programming language.

5. Performance Potential:
   - Speed optimization: I believe that, with additional optimizations, the code has the potential to match or even surpass the performance of Forth.
   - Enhancing execution speed: Exploring avenues for optimizing execution speed may necessitate certain modifications or refinements to the code.

6. Suitability for TEC-1 Programming:
   - The TEC-1 platform: I am considering the code and language as potential candidates for programming the TEC-1, a specific platform or system.
   - Pending issue with serial I/O: However, I have identified a challenge that needs to be resolved concerning serial input/output functionality for seamless integration with the TEC-1.

7. Analysis of Sample C Code:
   - Compression and lack of variable names: The sample C code received from Sandor exhibits significant compression, resulting in the omission of meaningful variable names.
   - Simplicity in execution model: Despite the code's compressed nature, its execution model is notably straightforward due to its reliance on character-based operations, albeit with a few exceptions.

8. Table Lookup Approach:
   - Representation of elements: Commands, variables, and user-defined functions are represented using single-character identifiers.
   - Efficient lookup mechanism: These identifiers can be efficiently resolved by performing lookups in a table consisting of 127 slots, facilitating rapid retrieval of associated addresses and actions.

9. Interpretation vs. Compilation:
   - Interpreted nature of the language: The code operates in an interpreted manner, executing the source code directly without prior compilation into machine code.
   - Importance of understanding interpretation: It is crucial to comprehend the interpretation process to effectively work with the code and leverage its functionalities.

10. Complexity of Code Understanding:
    - Requirement for expanded and commented version: I would strongly recommend obtaining an expanded and thoroughly commented version of the code provided by Sandor.
    - Accessibility through annotations: The current state of the code poses challenges for comprehension, necessitating additional explanations and annotations to facilitate understanding.

## Brian linked to `STABLE`
Brian provided a link to a `STABLE` repository where he refactored the code, suggesting it may be worth examining. Meanwhile, I have developed a JavaScript version called `ts-stable`, available at https://github.com/jhlagado/ts-stable. Additionally, you can access a functional instance of `ts-stable` running at https://jhlagado.github.io/ts-stable/. I plan to continue my work on this project, exploring JavaScript and C versions before eventually venturing into a Z80 implementation. You can find the `ts-stable` repository on GitHub at github.com/jhlagado/ts-stable.

## To run Forth in RAM from address 800-3000 using 6 stacked 2K RAM chips, 
you need to configure the constants in the `constants.z80` file accordingly. Here's a general approach:

1. Adjust memory layout: Modify the `constants.z80` file to reflect the desired memory configuration. Set the appropriate values for `RAM_START` and `RAM_END` to define the memory range you want to use for Forth (e.g., 800-3000).

2. Move code to RAM: To relocate the Forth code to the desired memory range, you need to modify the code itself. Update the starting address of the code from 0 to 800h to match the new RAM location.

3. Handle serial communication: Since serial communication is still required, ensure that the routine responsible for serial I/O is located in the correct memory location (in this case, at 38h due to interrupt mode 1). Adjust the relevant constants in the `constants.z80` file if needed.

4. Address the interrupt vector problem: Given the relocation of the Forth code to a non-standard memory location, you need to address the interrupt vector problem. Interrupt mode 2 might be complex, but there are alternative solutions. One option is to set up an interrupt handler that handles the interrupts and redirects them to the appropriate routines in the relocated Forth code. This way, you can still handle interrupts while running Forth from the desired memory range.

It is advisable to thoroughly test these modifications to ensure proper functionality.


## To locate each code block for each Forth word to use in subroutines, 
you can follow these steps:

1. Understanding the Forth engine: Familiarize yourself with the internal workings of the Forth engine. This includes understanding how Forth words are defined and executed.

2. Word labels and ASCII characters: In Forth, each word has a label with its name. The label usually follows the ASCII characters in the word itself. For example, the "add" word is called "PLUS," and the "multiply" word is called "STAR."

3. Locating code blocks: To find the code block for a specific Forth word, search for the corresponding label in the Forth source code. The label will typically point to the starting address of the code block for that word.

4. Setting up pointers: Before calling a Forth word from machine code, you need to set up the HL and DE pointers correctly. HL points to the current instruction, while DE points to the next instruction. Ensure that these pointers are properly set to ensure the correct execution flow.

5. Register usage: Forth may have specific uses for registers like BC and IX. Understand how these registers are used within the Forth engine, as they may have specific purposes or be used as temporary storage during execution.

6. Interfacing with machine code: In Forth, it is generally easier to call machine code routines from Forth rather than the other way around. Write your high-level routines in Forth and only call into machine code routines when necessary to optimize performance.

7. Learning from previous implementation: If you previously implemented Forth, reflect on that experience and use the lessons learned to improve your current implementation. Identify areas for improvement and apply your growing expertise to enhance the functionality and efficiency of the Forth system.

8. Collaboration for hardware support: Seek assistance from individuals like Craig Jones to obtain hardware support that complements your Forth development system. Collaborating with hardware experts can help create a more practical and effective Forth development environment.

Zoom chat offer: If you would like to discuss the workings of the Forth engine in more detail, I'm happy to help. We can arrange a Zoom chat where I can provide further explanations and address any specific questions you may have.





## ZedForth 
is a Forth implementation that aims for a final size of around 8K, slightly larger than 4.5K. It is intended to be a more comprehensive Forth compared to Firth, and there may be some code interchange between the two projects to strike the right balance. ZedForth follows a pattern developed by Hanson Ting, known as eForth, which he described in his book "Zen and the Forth Language" for the 8086 processor. I recommend reading the free PDF version of the book to gain insights into eForth.

While ZedForth is relatively small, it is under active development and still unfinished. It is being developed with a focus on Test Driven Development (TDD) strategies, ensuring a robust and well-tested implementation. Regular updates can be expected, so checking in periodically will provide visibility into the progress made.

For a more complete Forth implementation, you can explore STC-Forth, which is likely to be more understandable than Firth. STC-Forth adopts a "subroutine threaded code" (STC) approach, which involves a series of subroutine calls, offering a less mystical experience compared to direct threaded Forths like CamelForth.

In the pursuit of performance, I have started reevaluating design decisions and comparing different execution strategies. The goal is to create the fastest Forth implementation possible for the Z80, focusing on generating high-quality machine code that runs efficiently. The performance aspect was not given sufficient attention before, but it has now become a significant consideration. I plan to present some findings at the upcoming Forth 2020 meeting, and if the results are noteworthy, I will share the video with you.

This project is a collaborative effort with Craig Jones, although I recognize that his patience may be wearing thin due to the repeated cycles of writing and rewriting Forth implementations. The ultimate objective is to develop a solid Forth system that provides an alternative to running BASIC, which many consider less desirable.

Stay tuned for further progress updates and the ongoing refinement of ZedForth as we work towards achieving our goals.


## Forth discussions and collaborations within the TEC-1 group
I agree, more Forth discussions and collaborations within the TEC-1 group, combined with hardware projects, would be beneficial for fostering growth and innovation. When Forth code is combined with hardware projects by using `: code ;` concatenation, the possibilities for project expansion and integration are enhanced.

Indeed, a Forth-style assembler would be highly valuable. While traditional assemblers are often seen as underpowered in comparison to Forth, it is worth noting that Forth itself is essentially a sophisticated macro system. However, a dedicated Forth-style assembler would offer unique advantages and capabilities.

Regarding the Z80, it possesses some hidden features, such as the ability to perform a three-way `out()` instruction. This means it can simultaneously output three bytes on both the data and address lines. Although this feature exists, many developers still tend to adhere to the 8080 approach, possibly due to familiarity. After over 45 years since the Z80's introduction, there are numerous hidden or less commonly utilized features that we should explore further.

Assembly programming for the Z80 can be tedious due to its extensive instruction set, which consists of over 700 instructions. However, many of these instructions have limited functionality or overlap with similar instructions. This observation highlights the potential for developing a series of Forth compile-time words that operate in a more efficient and concise manner, streamlining the assembly process. Exploring such possibilities and designing optimized Forth words tailored to the Z80 architecture could greatly enhance development workflows.

I agree that it is worth dedicating more thought and discussion to these ideas and potential improvements. By considering the unique characteristics and capabilities of the Z80 and leveraging the power of Forth, we can unlock new possibilities for efficient and innovative development approaches.

## ZedForth
That's great to hear that you're making progress with ZedForth! It's understandable that it may take a bit more time before it's fully test-driven and ready to run on the command line. Assembling and fine-tuning an assembly language-based project like ZedForth can indeed be time-consuming. However, the advantage of investing time into the assembly language implementation is the potential for increased speed and efficiency.

I'm glad to see that you've started a series of posts on the assembly language aspects of ZedForth. Sharing your insights and knowledge with the community is valuable and contributes to the overall understanding and development of Forth.

Preparing a talk for the upcoming Forth 2020 Zoom is an exciting opportunity to showcase your progress and engage with others in the Forth community. Even if you weren't able to finish everything as originally intended, the work you've done so far is still valuable and demonstrates your dedication to the project.

Take the time you need to ensure the quality and functionality of ZedForth. Assembly projects require careful attention to detail, and it's important to maintain a thorough and meticulous approach. Best of luck with your talk and the continued development of ZedForth!

## Chuck M
"....I'm not at all interested in 8-bit systems. I'm not even interested in standard Forth; I prefer my more recent dialect. Forth is really most comfortable on 16-bit and up (I designed it on a 16-bit minicomputer originally). I'm zooming in for the Forth group. There will be two hours of presentations. As a guest, I'll be speaking first, and afterward, there will be informal chatter. But I know it will be very late by then (1 am). I'm still working on my Zedforth version, and it's progressing. I will continue documenting it so that you will have a better Forth to learn from, ZedForth. It should end up being a lot faster too, but it's not finished yet. The only way to run it is to execute the tests. I'll create the main once everything is in place. I'm still missing a lot of the interpreter. This is called "Test Driven Development." I write a test for a piece of functionality that fails (because it doesn't exist yet), and then I write as much of it as needed to make it pass. Then I write another test... repeat. It builds up code, is better tested, and needs less debugging to get it working. I have a very clear plan of the functions that I want to implement (Forths all look pretty alike). You can understand the tests. They are in files ending with `.test.z80`. The process is as follows:

```
_test
.... Some code I want to test here
_end
.... Some code that pushes values on the stack
_expect "error message if the test fails"
```

The test runs and leaves some items on the stack. It calculates a checksum. The next bit pushes the values that the code is expected to leave on the stack and calculates another checksum. If the two checksums don't match, then it aborts and prints the message. Otherwise, it runs the next test. The checksums are numbers that represent the values pushed on the stack and the number of items pushed. The documentation is out of date, but the main thing is that the Z80 stack is used for data (not addresses). The return stack is pointed to by `BC'` (the alternative BC). I use `BC', DE', and HL'` heavily for execution. Meanwhile, I use HL for the top of the data stack, which saves unnecessary pushes and pops. IX, BC, and DE are spare registers. I use IY as a fast way to jump...."







# Zoom update. 
The first two hours of the session were a bit of a train wreck, unfortunately. However, we eventually managed to turn it into a proper Q&A session. I was honestly a bit annoyed at the beginning. On the bright side, a video will be uploaded in a few days for those who couldn't attend. You can check it out at https://youtu.be/zMfdef-nYGY. Now, let's talk about the GA144 Powered by Lemonade-Bleach Battery. This remarkable chip is Chuck Moore's latest Forth creation, the GA144. It's incredibly low powered to the extent that you can run it using a battery made with lemon juice and bleach.


# Mint, the TEC-1 Rockstar: Exciting Developments Await!

I'm thrilled to share that Mint is about to take the TEC-1 by storm! Our team has been hard at work, and I can confidently say that Mint is almost complete. What's even more impressive is that it will run smoothly on a classic TEC-1, even without a 6850 ACIA. I believe this will be a game-changer, and I hope you'll share my enthusiasm once you give it a try.

Before we make any official announcements, I've advised Ken to hold off until we have video proof of Mint running flawlessly on the TEC-1. It's essential to demonstrate its capabilities before generating interest. At the moment, Mint is an exclusive feature for the TEC-1 😂, but rest assured, we plan to make it compatible with other platforms as well. The fact that it fits in just 2K is remarkable, considering the extensive efforts required to make it happen!

One of our key objectives is to make Mint lightning-fast, utilizing bit-banged I/O. Craig is diligently working on that aspect. Ken Boak and I are focused on creating comprehensive documentation to support Mint's implementation and usage. You can find our current progress at the following GitHub repository: [link to Mint Documentation].

Ken has done a fantastic job with the initial draft, covering stack manipulation and arithmetic fundamentals. However, our aim is to enhance the documentation with practical examples. We want to showcase the true potential of Mint through tangible projects. The result will be an even more valuable resource for users. Feel free to explore the repository at [link to Mint Documentation GitHub repository].

I've always believed that the best way to understand a language is to use it actively. Simply narrating its specifications falls short. While Mint originated as Ken's brainchild, I've taken the reins of the project and transformed it into a streamlined Forth variation. Leveraging my experience in implementing Sandor's STABLE language, I was able to refine the original Mint concept. However, it's important to note that many of the innovative ideas stem from my extensive background in writing Forth systems. The result is nothing short of impressive—a language that goes beyond Forth's capabilities by incorporating features like arrays. Mint is truly a comprehensive and versatile language.

Stay tuned for more updates on Mint's progress, as we prepare to unleash its power on the TEC-1 and beyond. This is just the beginning of an exciting journey, and we invite you to join us as we redefine what's possible in the world of programming.





# APL style 
I have been inspired by other array processing languages, and while I still need to study APL, I find it easy to write routines using APL-style operations like reduce, map, and filter. APL has a certain charm with its array-based approach and unique characters. It's intriguing, especially for smaller languages. If you're interested, you can check out an example of array reduction in APL [here](https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md).

APL has a passionate following, similar to other powerful yet underappreciated languages. B Ulmann and Bernd, for instance, have done remarkable things in this domain. Bernd even created his own APL-style Forth language. Personally, I aim to enhance the capabilities of MINT, my own language, so that it can handle larger projects. Due to the current 2K limit, I had to omit certain features, but I'm collaborating with Craig to design it for an 8K environment. Once that's accomplished, I believe MINT will become highly capable.

Even in its current state, MINT already demonstrates its power. Some parts of the language, such as the text line editor and the backspace handler, are actually written in Mint itself. Surprisingly, MINT can perform tasks like programming, driving, and reading ports. It can do anything that machine code can, including accessing all the TEC-1 hardware. This feature makes hardware exploration easier, as you can prototype in MINT before rewriting in machine code if needed.

To output a byte to port one, you can use the following syntax:
```
> #FF 1 \O    \\#FF is in hexadecimal
> #FF 
```
or
```
> 255 1 \O    \\255 is in base 10
```
 
 



## The bit-bang port talks to the terminal

The bit-bang port in MINT allows communication with the terminal, and Craig can provide you with all the specific details. The code for the bit-bang port is relatively straightforward, requiring less than 200 bytes for general bit banging and even fewer for the 6850 chip. To ensure accuracy, a 4MHz crystal is needed, and the communication speed is set at 4800 baud. However, if you have the appropriate baud crystal, you can achieve faster speeds with the chip, as it's essentially a divisor.

The implementation of the bit-bang port on MINT is similar to what Craig did on the original Southern Cross. It doesn't utilize interrupts, which means it has some limitations. Nonetheless, it's impressive that it performs as well as it does. In contrast, with an interrupt-driven ACIA (Asynchronous Communications Interface Adapter), you can paste text into your terminal program, and the TEC can receive it as fast as you can send it.

When using the bit-bang approach, pasting text will require a delay of around 20ms between each character. Despite this delay, it still functions effectively. Therefore, you can edit your program on your laptop and use cut and paste functionality to send code to MINT. The delay you experience is a feature of the terminal program itself. I recommend using Tera Term, which you can find at the following link: [https://ttssh2.osdn.jp/index.html.en](https://ttssh2.osdn.jp/index.html.en).

# ROM ready soon
That's great news! We're working hard to have a ROM ready soon, and our plan is to announce it in December 2021. I'm really excited about this release, but Craig wants to ensure that some issues on his 6850 board are fixed before we proceed. Thankfully, the board has automated tests, which gives me a lot of confidence in its reliability. Having these tests in place means I can refactor the code without worrying about accidentally breaking anything without realizing it.

Right now, the code runs smoothly in asm80. If you're interested, you can try it out yourself by importing the repository from https://github.com/monsonite/MINT into asm80. Once you've done that, you can emulate the file "TEC-1ROM10.z80" and explore its functionality firsthand.

It's interesting to note that the term "refactor code" became more popular within the Forth community in the 1980s. Although it has a mathematical touch to it, programming with a stack structure is quite similar to working with algebra. Refactoring is a common term in software engineering and refers to the process of improving or restructuring existing code without changing its functionality. It's a crucial aspect of software development that helps make code more readable, maintainable, and efficient.


# Syntax
When you execute `> 1 2 + .`, the output is `> 00003`. Personally, I would prefer it to display as `> 3` without the leading zeros. It's something I plan to address and fix in the future, so it presents the output in a more concise manner.

MINT currently doesn't have a dictionary, so it consists of all the symbols and many alternate combinations. For example, to count to 100, you can use `10(.)`. The numbers are aligned like hexadecimal numbers, which helps with readability. Due to the limited space available, any improvements or enhancements will have to wait. However, the README file contains the entire language presented in a table format.

In MINT, you can declare definitions using uppercase letters, limited to the 26 letters of the alphabet. For example, `:A `hello World`;` would define a definition called "A" that prints "hello world". You can think of MINT as similar to ZX81 BASIC but with a 2K memory constraint instead of 8K, and it runs faster. It has similarities to the Jupiter Ace but with a 2K limitation. Did I mention it's only 2K in size? 😅 I believe you'll find it easier to read and understand MINT's code compared to Firth. 

If you define a few definitions, you can list them by pressing Ctrl+L. You can edit an old definition using Ctrl+E, which prompts you to select the letter of the definition you want to edit. Lowercase letters can be used as variables. Many commands are accessed using the `\` symbol. The state of the stack can be viewed by pressing Ctrl+P. Any feedback you provide would greatly help us improve MINT. I try to keep the README up to date, although the documentation may lag a bit, but it's generally quite comprehensive. Just give it some time to get familiar with it.

One of the great things about MINT is that you have the variables `a` to `z` at your disposal, which reduces the need for extensive stack manipulation compared to Forth. Additionally, there's a lesser-documented feature where you can use `\a` to `\z` as well, giving you a total of 52 variables! I used a symbol to mark a character following `:A .... ;` or `:<char>.....;`. To run the definition, you can use `\G`. For example, `?A\G` would achieve the same result as simply `A`.

You're correct that the wording and terminology in MINT can be improved. The word "opcode" is used, but there are both user-defined definitions and built-in operations, which are represented by a single character. We refer to them as operations, but nailing down the precise terminology is certainly a challenge. Some familiar concepts from other languages are present, but the syntax is unique. For instance, `"`, duplicates the top of the stack because there are two ticks side by side. In Forth, this is known as DUP. Similarly, `'` drops the top of the stack, as it's represented by a single tick, which is DROP in Forth. Most of the operations make sense once you become familiar with them. For logical operations, `&`, `|`, `^`, `~`, and `\\` are used for AND, OR, XOR, INVERT, and BACKSLASH (a logical operation) respectively. There's one peculiar operation that I can blame Ken for 😂, which is `{` for shift left and `}` for shift right. It may seem strange at first, but you'll get used to it. Most concepts are quickly learned and make sense once you become familiar with them.


# Is it bug free? 
While I believe MINT is relatively bug-free, it's not very forgiving when it comes to user errors, so it can crash in certain cases. For example, if you enter a `;` without a matching `:` preceding it, it can lead to a crash. Currently, error handling is minimal to save space, assuming that users know what they're doing. However, I don't think there are any significant bugs in the language itself. The tests I've conducted help ensure its stability and reliability. 

To further enhance the language's robustness, it might be beneficial to have an editor called "Lint" (rhyming with MINT) that can catch and report errors during development. Rather than rewriting the MINT source, it's advisable to develop most utilities within MINT itself.

If you check the repository, you'll find a file named `test.z80`, which contains numerous tests. You can gain insights into MINT by examining these tests. However, please note that the assembler forces me to write `\` as `\\`, so you'll need to remove the second `\` before entering the code on the MINT command line.

One powerful feature of MINT is the ability to create arrays. For example, you can create a 16-bit value array by simply typing `[1 2 3]`, and MINT will allocate the array, push its pointer onto the stack, and also provide the array's length. Additionally, you can declare a byte array using `\[1 2 3]`, and MINT will return the address and length of the array in bytes. These array capabilities make MINT quite versatile despite its simplicity. Although string support is not available in the current version due to space limitations, it is planned for the next version. In the meantime, you can print strings of text by using backticks (``hello``) instead of single quotes ('), where the backtick symbol is located on the keyboard.


# Crag Jones
"My job is to get MINT running on the TEC/SC, so I have to learn how to program it myself. I'm not a Forth guy either, so it's going to be a steep learning curve for me. Ken and John have done an impressive job squeezing a lot into the 2K space of the original TEC ROM."

Indeed, MINT is designed to run through a serial port. The main goal is to make it compatible with the old TEC-1 system, which consists of 2K ROM and 2K RAM. To achieve this, an additional serial port needs to be added to the original TEC-1 setup. You have the option to use either bit-banging, similar to the SC (Southern Cross) implementation, or the 6850 ACIA (Asynchronous Communications Interface Adapter). The tec-APUS board, along with its math chip, would be a perfect fit for running MINT and enabling higher-level mathematical operations. It adds to the excitement and fun of the project.

To expand the TEC board's input/output capabilities, a modification will be necessary. Craig plans to discuss this with CH (presumably a collaborator or colleague) to gather their thoughts and expertise. Currently, they are about a day away from trying out the APU (presumably referring to the tec-APUS board). Until they ensure its full functionality, it's best not to get too excited about another revision just yet.


#  Back to John...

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


# Speed
we measured some rough speeds, MINT is at least 10 times faster than BASIC on a Z80, maybe a 10th the speed of native but we'll have to see, so for a 4 mhz clock is that like 400 kHz clock, we need to come up with more representative programs in native and MINT to get a fair comparison, right now we are just doing raw loops with nothing in them. On a 4Mhz Z80 run MINT, it would be a 10th less of the speed of native, that's a guess, so that means it would act like a native z80 running at 400 KHz. Given that the original tec-1 ran at like 100 Khz and Mon-1 expects that to do music, I think we have enough speed. I was worried about this for a while but it seems pretty good. I need to give it more realistic benchmarks though, ones with calculations before I make too many claims. Take a look at this example because it uses a number of MINT concepts, you can use the documentation 

- https://github.com/tec1group/MINT-documentation/blob/main/counter.md 
- https://github.com/tec1group/MINT-Documentation/blob/main/All_Chapters.md
 

# BASIC
I don't know why this was the only option back in the 1980s, There was one Forth based Sinclair clone but not much else. These days it's all MicroPython but thats slow also on small machines, maybe the change was so radical, Forth can look off world to the lazy eye. So it may have fallen between machine code and high level language. The target for MINT is for machine code programmers who want to prototype quickly. The interactivity and no assembler or compiler is the main selling point. But you still need to understand bits, bytes, memory and ports. The techniques of Forth style programming can be daunting at first but I think there are some good practices to learn. Also I thought MINT is easier to use than Forth. Anything you learn in MINT can be applied to Forth however the best thing is there are lots of global variables available so you can get away with less stack juggling. You can take the regular Forth and write the MINT equivalent. Using variables is easier while learning and trying things out. The system is still limited though, keep in mind it's a 2K language, but we can explore how to work with those limitations and to expand and improve them. Tiny basic, the smallest basic is still 4k, add more RAM and you can write more code. It uses a heap, so you don't always have the use the variables. You can create arrays of any length in memory. Yeah a big part of introducing MINT to the TEC-1 group should be the explain how the ROM works.


# Trampoline
That's a definite speed feature I learned from Australian Forther; Peter Jakacki. It means you only need to look up a byte instead of a 16 bit word, this makes the lookup much faster, maybe double. But it means that you need to jump elsewhere if the code is too long to fit in the 256 byte page, hence the "trampoline" which is Ken's term he learned from the Gigatron guys. So you put your primitives in that first page and jump out for the longer routines. A byte gives you one in 256 bytes to jump to. You can put a routine right there or a jump. Short really common routines are inlined in the 256 bytes but you can't fit everything in there. So all the classics are there like dup, drop, swap etc.


# Classic toggle a LED
what would the MINT code look like ? 
```
1 2\O 0 2\O  \\in ver 1.0
```
Also a flashing LED might needs a delay so maybe add `1000()`. The `2\I` reads the port and puts the result in the stack. `\I` and `\O` are examples of `\` commands, that's how I expanded the vocabulary from tiny languages like STABLE and made it more capable like Forth. So retrospectively we should revisit all past Talking Electronics ASM code examples to MINT. Also BASIC, C, Fortran, regular Forth and more is not off limits.


# Advanced examples
I implemented map, reduce and filter over arrays. There is a lot of power in arrays. Just a sample https://github.com/monsonite/MINT-Documentation/blob/main/reduce.md . It shows how you can do a bunch of different actions with little code. It's main job is to fill the gap between full on assembly language which I consider to be hard and interfacing to hardware. So MINT is not meant to be advanced. Ee can improve it to make it more useful. I think Craig is enjoying playing with it with his hardware, so I think it may work out good for a few people who like to make things. I'm not expecting it to be a good success outside of say three or four people in the group. Anyway I'd say your interest in Forth on the TEC-1 was a big part of the reason why MINT exists. We have do some outstanding project to put it in. We have to do HARDWARE projects with it. That is the only way to get tec-1 members interested in it. It's a lot easier for people to make hardware than to write software. There are some exceptions like Brian but most are hardware first people. Also you can embed MINT in your machine code very easily too. eg,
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


# Video transcript 
 blank blank blank blank blank blank blank blank blank blank blank blank blank blank blank blank 




# Integrating INT 38 Interrupts with MINT and Z80

### Overview
This document describes how to integrate a 9511 co-processor with a Z80 microprocessor, utilizing MINT (a scripting language for hardware interaction). When the 9511 completes a calculation, its SVREQ pin goes active low, triggering an INT 38 interrupt on the Z80. This guide will show how to handle the interrupt in MINT and manage transitions between machine code and MINT code.

### Steps for Using the Interrupt with MINT

1. **Setup the ISR (Interrupt Service Routine)**:
   The Z80 INT 38 interrupt will trigger a routine written in machine code. This machine code can transition into MINT to execute code and then return to the main program.

   Example code to set up ISR:
   ```forth
   : SET-ISR   \ Routine to set up ISR to point to machine code
   ( addr -- )     \ Input: the address of machine code to execute
   \d !            \ Store the machine code address into the pointer variable \d
   ;
   ```

2. **Handling the Interrupt**:
   When the interrupt is triggered, it jumps to a handler that fetches the address from the pointer variable (`\d`) and executes the associated machine code.

   Example ISR handler:
   ```forth
   : ISR-HANDLER  \ This is the interrupt service routine
   \d @         \ Fetch the machine code address from the pointer variable \d
   EXECUTE      \ Execute the machine code routine
   ;
   ```

3. **Executing MINT from Machine Code**:
   You can execute MINT code from within your machine code by using a string passed to the MINT interpreter. Ensure you manage the stack correctly.

   Example MINT execution from machine code:
   ```forth
   : EXECUTE-MINT  \ Example of executing MINT from machine code
   \^           \ Command to execute MINT
   ;            \ End of definition
   ```

4. **Initializing the Interrupt Vector**:
   Set up the Z80 to point the INT 38 vector to your ISR handler.

   Example:
   ```forth
   : INIT-INTERRUPT
   [ ' ISR-HANDLER ] 0x38 !   \ Set interrupt vector at $38 to ISR handler
   ;
   ```

5. **Managing the Stack**:
   The Z80 stack holds return addresses, while MINT also uses a data stack for variable handling. Ensure the machine code routine cleans up any stack entries left by MINT to avoid stack corruption.

   Example approach for a clean MINT routine:
   ```forth
   : CLEAN-MINT
   call enter
   .cstr "3 2 + a !" \ Store result in a variable
   ret               \ Return cleanly
   ;
   ```

### Key Concepts

- **INT 38 and Z80 Interrupts**:
   When the 9511 finishes its task, it lowers its SVREQ pin, triggering an INT 38 interrupt on the Z80. This interrupt jumps to the address stored in the $38 vector, which should point to your ISR.

- **Machine Code and MINT Interaction**:
   MINT code can be executed by transitioning from machine code to MINT via the interpreter. The key challenge is managing the stack and ensuring return addresses are preserved.

- **System Variables**:
   MINT allows the use of system variables to manage program state and interaction with hardware. The interrupt vector should be easily accessible in MINT, possibly using a variable like `/x` to track interrupt sources.

### Example Code: Handling Interrupt and Executing MINT
```forth
: SET-ISR   \ Set ISR pointer
( addr -- ) 
   \d !     \ Store machine code address
;

: ISR-HANDLER   \ Interrupt service routine
   \d @      \ Get ISR pointer
   EXECUTE   \ Execute machine code
;

: EXECUTE-MINT \ MINT execution routine
   \^        \ Enter MINT
   ;         \ Return to machine code
;

: CLEAN-MINT \ Clean MINT routine to handle stack
   call enter
   .cstr "3 2 + a !" \ Simple MINT calculation
   ret               \ Return cleanly
;

: INIT-INTERRUPT   \ Set interrupt vector
   [ ' ISR-HANDLER ] 0x38 !  \ Point INT 38 to ISR
;
```

### Best Practices
- **Test Incrementally**: Start by writing a basic ISR that handles a RST 38 instruction. Once verified, add MINT execution.
- **Keep the Stack Clean**: Avoid leaving data on the stack after a MINT call. If necessary, store results in variables.
- **Update MINT to Expose INT 38**: MINT should expose the INT 38 vector through a system variable for easier access.

### Conclusion
By following this guide, you can successfully integrate a 9511 co-processor with the Z80 using MINT, managing interrupts via the INT 38 vector. This setup allows for efficient hardware interaction and real-time control in embedded systems.


PPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP

## Interrupt Handling in MINT-2

MINT provides a mechanism to handle interrupts, allowing you to execute custom functions when an interrupt occurs. This is particularly useful for responding to hardware events or simulating interrupts in your programs.

### Overview

- **Interrupt Handler Function**: MINT uses the uppercase variable `Z` to store the interrupt handler function. When an interrupt occurs, the function stored in `Z` is executed.
- **Interrupt Types**: MINT handles both software interrupts (via RST instructions) and hardware interrupts (such as `INT` and `NMI` signals on the Z80 microprocessor).
- **Interrupt Vector**: The type of interrupt can be determined by inspecting the `/v` system variable within your interrupt handler function.

### Setting Up an Interrupt Handler

To set up an interrupt handler in MINT:

1. **Define the Interrupt Handler Function**: Store your interrupt handling code in the uppercase variable `Z` using the `:` and `;` operators.

   ```mint
   :Z `Interrupt occurred` /N ;  // Define a function that prints a message
   ```

2. **Enable Interrupt Handling**: MINT automatically executes the function in `Z` when an interrupt occurs, including software interrupts triggered by RST instructions.

### Triggering Software Interrupts

Software interrupts can be triggered by calling one of the RST (Restart) addresses. RST instructions are akin to subroutine calls to fixed memory locations and are often used for interrupt handling.

- **RST Addresses**:

  - `RST 0`: Address `$0000`
  - `RST 1`: Address `$0008`
  - `RST 2`: Address `$0010`
  - `RST 3`: Address `$0018`
  - `RST 4`: Address `$0020`
  - `RST 5`: Address `$0028`
  - `RST 6`: Address `$0030`
  - `RST 7`: Address `$0038`

- **Triggering an RST Interrupt in MINT**:

  Use the `/X` operator to jump to an address, effectively simulating a software interrupt.

  ```mint
  8 /X  // Jump to address $0008 (RST 1)
  ```

  This code pushes the current location onto the stack and jumps to address `$0008`, simulating an interrupt. Upon execution, the interrupt handler function in `Z` is called.

### Example: Handling a Software Interrupt

```mint
:Z `Hello from Interrupt` /N ;  // Define interrupt handler
8 /X                           // Trigger RST 1 interrupt
```

**Explanation**:

- The function stored in `Z` will print `Hello from Interrupt` when an interrupt occurs.
- `8 /X` simulates an interrupt by jumping to the RST 1 address (`$0008`).
- When `/X` is executed, MINT pushes the current execution address onto the stack and jumps to `$0008`.
- The interrupt handler `Z` is called, and after it completes, execution returns to the point after `/X`.

### Determining the Interrupt Source

Within your interrupt handler function `Z`, you can determine which interrupt occurred by inspecting the `/v` system variable.

```mint
:Z
  `/v = ` /v . /N  // Print the value of /v
;
```

- The `/v` variable contains information about the interrupt.
- By printing `/v`, you can see which RST address triggered the interrupt.

### Handling Hardware Interrupts

- **Hardware Interrupts**:

  - **`INT` (Interrupt Request)**: Typically handled by RST `$0038`.
  - **`NMI` (Non-Maskable Interrupt)**: Typically handled by a specific memory location (e.g., `$0066` in Z80 systems).

- **Note**: Testing hardware interrupts like `INT` and `NMI` may not be possible in some emulators (e.g., asm80) due to limitations or the way peripherals are emulated.

### Example: Full Interrupt Handling Code

```mint
:Z
  `/v = ` /v . /N       // Print the interrupt vector value
  `Handling Interrupt` /N
;
8 /X                    // Trigger RST 1 interrupt
```

**Expected Output**:

```
/v = 8
Handling Interrupt
```

### Considerations

- **Register Preservation**:

  - When handling interrupts, especially hardware interrupts, it's important to preserve the CPU registers that may be altered during the interrupt service routine.
  - In MINT, this may require additional handling to save and restore registers if necessary.

- **Returning from Interrupts**:

  - After the interrupt handler function `Z` completes, MINT will return to the point where the interrupt occurred.
  - This ensures that your program continues execution seamlessly.

### Testing Interrupts on the TEC-1

- **TEC-1 Compatibility**:

  - MINT was designed to run on the TEC-1 single-board computer, which uses a Z80 microprocessor.
  - When running MINT on the TEC-1, triggering an `INT` or `NMI` hardware interrupt will execute the function stored in `Z`.

- **Limitations with Emulators**:

  - Some emulators may not fully support hardware interrupt testing due to how they emulate peripherals.
  - Software interrupts via RST instructions can still be tested using the `/X` operator.

### Summary

- **Defining Interrupt Handlers**: Use `:Z ... ;` to define the interrupt handler function.
- **Triggering Interrupts**: Use `/X` with an RST address to simulate software interrupts.
- **Identifying Interrupts**: Check the `/v` variable within your handler to determine the source.
- **Handling Hardware Interrupts**: While possible on actual hardware like the TEC-1, testing may be limited in some emulators.

### Additional Notes

- **Software vs. Hardware Interrupts**:

  - **Software Interrupts**: Triggered by RST instructions and can be simulated in MINT.
  - **Hardware Interrupts**: Triggered by external events (`INT`, `NMI`) and require hardware support to test fully.

- **Preserving System State**:

  - Ensure that any critical registers or system states are preserved during interrupt handling to prevent unintended side effects.

- **Refinement**:

  - The interrupt handling mechanism may require refinement to handle specific use cases or to ensure compatibility with other parts of your program.

**Example of a Refined Interrupt Handler**:

```mint
:Z
  // Save necessary registers if required (pseudo-code)
  // Your interrupt handling code here
  `Interrupt Handled` /N
  // Restore registers if they were saved
;
```

Remember that proper interrupt handling is crucial for system stability, especially when dealing with hardware interrupts. Always test your interrupt handlers thoroughly in the environment where they will be used.

////////////////////////////


# if (then) /E(else )
```

Wed 10:28 PM
You sent
HI am trying to get my head around how i might use /F with if (then)(else).. i tried :A 1 0 =  /F= (1)(0);
:B 0 0 = /F= (1)(0);
:C -1 0 = /F= (1)(0); and got some crazy stuff


John
Sure /F= should work like 0= and that should invert the boolean's value
John
But if you are using mint2 the if else has changed
John
Else is marked by the /E command so

1 0 = /F = (true) /E (false)
John
John Hardy
I decided that ()() was weird syntax because you couldn't put spaces between the () and (). This made it a special syntax which I didn't like
````

