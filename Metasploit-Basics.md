What is Metasploit? 
> Metasploit is a large collection of exploits categorized and documented to allow penetration tester (or really anyone in fact) test different exploits on a host.

## How to use Metasploit?
Information gathering is key to enabling the best usage of metasploit. Metasploit is like a big library, and without the author's name it will be difficult to discover which book to use. Once some information about services and modules are discovered, start searching for old/not maintained. Once discovered, use the following command to aid in searching for the exploit:  
`/usr/share/metasploit-framework/modules | grep -e "[relevant keyword]" -e "[another relevant keyword]..."  

This command should aid in discovering some exploits cataloged in Metasploit.

***
When an exploit is discovered, its time to start the metasploit console with the command `msfconsole`.  
![image](https://github.com/user-attachments/assets/34cda4d6-578d-4259-a957-1b12b119607e)  

From the console, type in `use` then the URL of the exploit from `/usr/share/metasploit-framework/modules`. I am using another module as an example, but likely mine will not be the one used.   
![image](https://github.com/user-attachments/assets/23bcf700-cff0-4be7-8b41-51b07473b946)  

If everything worked properly, the text should have turned red. If this is so, type `options` to see the variables for the exploit to rearrange. 
![image](https://github.com/user-attachments/assets/0e845955-f59b-470b-bc7c-2e74dede7d31)

To change each option, the syntax `set [option name] [value]  
![image](https://github.com/user-attachments/assets/aeb0e72f-f525-435b-8e6e-f6a12b999424)

Once every desired option has been changed, the command `exploit` can be used. Notice the session number.   
![image](https://github.com/user-attachments/assets/e38aa96b-58f6-4ee6-96b3-cf1db79bc1f9)

The following commands can be used:
|Command|Usage|
|session [session number]|Selects a session to be active|
|getuid|Gets the username of the session|
|shell|Allows the creation of the shell to be used|