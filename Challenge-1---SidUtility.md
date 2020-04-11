This is a retrospective look at **Challenge 1**. The logbook.txt file (supplied in the **SidUtility** project) labours through the steps that led to the creation of this code. Here I supply a more direct narrative description of what we ended up with.

# Projects
There are two projects in the solution that address challenge 1, namely **SidUtility** and **UnitTestSidUtility**. Both of these projects are written in the C# programming language. 

**SidUtility** builds a console application that simply displays the human readable for of your own User SID. It also contains a class called _SidUtility_ that provides the code needed to meet the challenge.

**UnitTestSidUtility** provides tests for _SidUtility_ and, when running those tests, a pass result demonstrates that the challenge has been properly answered. 

## Source code files
You should focus your attention on _SidUtility.cs_, so we will describe the supporting code, and then dismiss them from the discussion.

**Challenges\SidUtility\Source Files **

_Advapi32.cs_ - This source acts like a partial header file to provide access to built-in windows code namely advanced api dynamic link library. Advapi32.dll is a native dll which (amongst other things) provides security SID and TOKEN lookup, acquisition, and formatting methods. These are needed by client code that implements role-based security.

_Kernel32.cs_ - as above but for kernel32.dll. Low-level operating system functions for memory management and resource handling. 

_Program.cs_ - this is the console application, containing the program entrypoint.
_SidUtility.cs_ - this is where it all happens - see below. 

**Challenges\UnitTestSidUtility\Source Files**

_UnitTestSidUtility.cs_ - this code provides a set of self-contained scenario based tests of the code.

### SidUtility methods

Rather than 

