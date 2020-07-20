#### Firewall Check

```cmd
$ telnet github.com 443
Trying 140.82.118.3...
Connected to github.com.       [Firewal enabled]
telnet: connect to address 10.55.72.14: Connection timed out  [Firewal disabled/not-enabled]
```

> [PortQryUI](https://www.microsoft.com/en-us/download/details.aspx?id=24009) - User Interface for the PortQry Command Line Port Scanner. <sup>[support.microsoft](https://support.microsoft.com/en-za/help/310099/description-of-the-portqry-exe-command-line-utility)</sup>

Portqry.exe is a command-line utility that you can use to help troubleshoot TCP/IP connectivity issues. Portqry.exe runs on Windows 2000-based computers, on Windows XP-based computers, and on Windows Server 2003-based computers. The utility reports the port status of TCP and UDP ports on a computer that you select.

![](https://social.technet.microsoft.com/Forums/getfile/207319)

Portqry.exe reports the status of a TCP/IP port in one of the following three ways:
 * Listening : A process is listening on the port on the computer that you selected. Portqry.exe received a response from the port.
 * Not Listening:  No process is listening on the target port on the target system. Portqry.exe received an Internet Control Message Protocol (ICMP) "Destination Unreachable - Port Unreachable" message back from the target UDP port. Or if the target port is a TCP port, Portqry received a TCP acknowledgement packet with the Reset flag set.
 * Filtered: The port on the computer that you selected is being filtered. Portqry.exe did not receive a response from the port. A process may or may not be listening on the port. By default, TCP ports are queried three times, and UDP ports are queried one time before a report indicates that the port is filtered.

----

#### [PuTTY](https://www.putty.org/) is an SSH and telnet client

![](https://www.putty.org/Putty.png)

----

#### [**_WinSCP_**](https://winscp.net/eng/download.php) _Free SFTP, SCP and FTP client for Windows_ <sup>[Documentation](https://winscp.net/eng/docs/start)</sup>

WinSCP is an open source free SFTP client, FTP client, WebDAV client, S3 client and SCP client for Windows. Its main function is file transfer between a local and a remote computer. Beyond this, WinSCP offers scripting and basic file manager functionality. 

WinSCP functionality

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/commander.png?v=2351)

Main Features

* Graphical user interface 
* Integrated text editor 
* All common operations with files
  1. Binary and text transfer modes
  2. File masks for selecting files
  3. Operation masks for changing filenames
* Scripting and task automation 
* Translated into many languages 
* Advanced transfer settings