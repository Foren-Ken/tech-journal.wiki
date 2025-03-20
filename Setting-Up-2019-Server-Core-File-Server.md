## What is Server Core?
"The Server Core option is a minimal installation option that is available when you're deploying the Standard or Datacenter edition of Windows Server. Server Core includes most but not all server roles. Server Core has a smaller disk footprint, and therefore a smaller attack surface due to a smaller code base." [Microsoft](https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core)  

## What is a File Server
A very basic seeming server which stores and manages files for multiple users. It seems like centralized storage which can be accessed anywhere on the network by authorized users. 

## How to set up Server Core as part of a Domain
### Prep:  
Use the command `powershell` to use a powershell terminal in the provided cmd.exe window.

### Change host name
Using powershell, the following command will change host name (restart required).  
`Rename-Computer -NewName [New Host Name]`

## Change IP Config
Using powershell, the following commands can check and set up IP config.  
`Get-NetIPConfiguration` to check the current configuration  
`New-NetIPAddress -InterfaceIndex [Check Config To See Index] -IPAddress [Static IP Address] -PrefixLength [CIDR without the /] -DefaultGateway [Default Gateway IP]`


