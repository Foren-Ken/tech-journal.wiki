Location:  
C:\Windows\Prefetch  

Usage: 
These prefetch files are created whenever an executable is used on the system.  
The contents of Prefetch is the following:
|Offset|Length in Bytes|Item Description|
|--|--|--|
|0x0|4|The Version Signature: Each file signature including and before Windows 11 has the following format `XX:00:00:00` where XX represents the version of windows: <br> Windows XP/Windows 2003: 0x11 <br> Windows 7/Windows Vista: 0x17 <br> Windows 8.1: 0x1A <br> Windows 10: 0x1E <br> Windows 11: 0x1F
|0x4|4|File Signature: [Here lies file signatures](https://www.garykessler.net/library/file_sigs.html), this value displays header of the file (which commercially is after the version signature) and confirms the type of file being used. The file signature for this file is 0x53:43:43:41. 
|||
|||
|||
|||
|||
|||