# CHALLENGE ASSIGNMENT
Write a function that given a file path returns the type of executable file 
that file is and if it is a 32 or 64 bit image.

Having these possibilities:

typedef enum _EXECUTABLE_TYPE

{
	FileExeTypeNone, // _or invalid exe_

	FileExeTypeDll, _the file is a DLL_

	FileExeTypeExe, _the file a normal EXE file_

	FileExeTypeSys, _the file is driver_

	FileExeTypeDosExe, _the file is a dos style executable_

	FileExeTypeMax 
} 

EXECUTABLE_TYPE,*PEXECUTABLE_TYPE;

Function header: EXECUTABLE_TYPE GetFileExeType( __in PCHAR FilePath, __out PBOOLEAN *Is64BitImage);
 
Test the function with different file paths from Windows\system32 and Windows\system32\drivers folders and check if you were right.
