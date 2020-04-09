# Welcome to the Challenges wiki!
This Wiki starts by describing **Challenges**. To get started more directly refer to this [Quick-Start-Guide](https://github.com/JackHeeley/Challenges/wiki/Quick-Start-Guide).

This repository contains a Visual Studio solution from 2015 which I wrote in a private capacity, when I saw these "challenges" being set as part of a developer recruitment initiative at my place of work. A great idea, but the challenges actually set turned out to be too demanding to use in the selection process (they asked for too much time from candidates in an interview scenario). 

Still I enjoyed responding to them by writing this code, and the outcome has some value as a reference work. I have since upgraded it to _Visual Studio 2019 Version 16.5.3_, and am now publishing (under GNU 3.0 public license) it as a reference work. 

## Who should use this?
1. This is primarily help for the **Windows developer community**, but PeCoff is adopted more widely than just Windows.

2. If you need to reliably **identify** all the various **types of executable code** that you might encounter running on a computer system, then the PeCoffDecoder project will give you some insight about how to go about it, and it gives you a head start.

3. If you need to check and apply or **extend controls based upon authorisations** granted to subjects under the Windows security model, then the SidUtility project will also give you some tools to help you get started.

4. If you are a **student**, maybe thinking about a career in **programming** or maybe **cyber security**, ... well this is _"old school"_, but that's often the best way to get started. Anybody CAN - though few will - see this as a "modelling kit" and want to build it themselves and see how it works/runs. It IS FUN to step through execution under the debugger (if you are minded that way), and you will learn something about how computers work.

5. If you know c and c++ from the past, but **are a bit rusty**, then PeCoffDecoder and its unit test is a small/modest but very accessible example of what has since become known as "modern" c++. If you'd like to go further and see a more recent introduction to STL GSL and general all round good design practices, then check out [App3Dev](https://github.com/JackHeeley/App3Dev/wiki).

6. If you know a bit of c#, but are **fed-up struggling** with the downward spiral of chaos arising from teams continuously "hand crafting" and extending their own bridge work to native dlls, then the SidUtility project shows a way out. It demonstrates some simple hygiene rules/discipline, provides links that will help you write good bridging code, and keeps things tidy (generally indicates how to keep your pinvokes organized and accessible).

7. If you **aren't sure how best to do test-driven development**, this solution contains a small example. It offers you a clean reusable extendable example, using (more or less) the orthodox test support from Microsoft. It is good to see that native and managed code tests coexist in the same solution without that causing any tooling problems (well done the visual studio development team!).

8. _utf8_assert.h_ demonstrates a way (a bridge) to extend utf8 string encoding to unit tests. This hides string encoding issues from the casual reader of unit tests, **avoids a need for alertness and explicit string translations** when using Microsoft's CppUnitTestFramework, and helps keep the c++ unit test write- and readability on a par with the c# tests.

## How can I find out more?
This work is intended to be self-contained and self-explanatory. Please refer to these wiki pages, the project readme files, code and comments, for all the hints you should need. I've done my best, but of course you may still need to puzzle! 

Google is you dubious friend here. - "I'm mean and pernicious, though you think I'm delicious, I'm the best you can get, have you guessed me yet? I'm the slime, oozing out from your TV set" (or in this case your video monitor). _I am the slime Frank Zappa 1973_.

**HINT** The Documentation folders in the downloaded projects both include "logbook.txt" files that walk you through my learning process, and are a diaries describing how these program were developed, and what I (with my bckground) had to think about and research to rise to these challenges.

