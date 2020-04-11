The challenges that motivate this material are given below. If you have the background, and feel the challenge, you might want to try to solve them yourself. Be my guest, my logbooks record that I made some encouraging progress after a few hours of research - by which I really mean _goofeling_ of course.

## Challenge Assignment 1
1) Write a function that takes a SID as a parameter and returns the sid as a string, the user-name and the domain name of that SID. If user-name and domain are not possible return
only the sid as a string.You can write the code in C# but if you do I want you to use pinvoked win32 functions to manipulate SIDs.

Example:

`    PCHAR 
GetFormattedSid(
    __in PSID Sid
    );
`

Now if I run this function I would expect this kind of output:

`PCHAR sidFormat = GetFormattedSid(mySid);
`
`if (sidFormat != NULL)
{
       printf("%s\r\n", sidFormat);
       free(sidFormat);
}
`

output:   XXX\john.doe : S-1-5-21-545567299-1214874287-2695372293
 

Test the function by giving the SID of the current thread as input.
Now also test the function by giving the SID of a service that runs under another user.​

Do these tests programmatically not, hardcoding the SIDs in.

## Challenge Assignment 2
Write a function that given a file path returns the type of executable file 
that file is and if it is a 32 or 64 bit image.

Having these possibilities:

Function header: 

`    typedef enum _EXECUTABLE_TYPE {
`

`       FileExeTypeNone,   // or invalid exe
`

`       FileExeTypeDll,    // the file is a DLL
`

`        FileExeTypeExe,    // the file a normal EXE file
`

`        FileExeTypeSys,    // the file is driver
`

`        FileExeTypeDosExe, // the file is a dos style executable
`

`        FileExeTypeMax 
`

`    } EXECUTABLE_TYPE,*PEXECUTABLE_TYPE;
`

Function header: 

`    EXECUTABLE_TYPE GetFileExeType( __in PCHAR FilePath, __out PBOOLEAN *Is64BitImage);
`
 
Test the function with different file paths from Windows\system32 and Windows\system32\drivers folders and check if you were right.


