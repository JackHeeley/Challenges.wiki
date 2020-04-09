# CHALLENGE ASSIGNMENT 1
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
