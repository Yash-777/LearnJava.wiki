#### Windows Command Line [`ping, taskkill, netstat, telnet`], Keytool [`ssl, codesigner`]

#### [NETSTAT.exe](https://ss64.com/nt/netstat.html) <sup>[wiki](https://en.wikipedia.org/wiki/Netstat)</sup>

netstat (**net**work **stat**istics): In computing, netstat is a command-line network utility that displays network connections for Transmission Control Protocol, routing tables, and a number of network interface and network protocol statistics.

Display current TCP/IP network connections and protocol statistics.

#### [TASKKILL](https://ss64.com/nt/taskkill.html)

[TaskKill](https://www.windows-commandline.com/taskkill-kill-process/)<sup>[microsoft.com](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/taskkill)</sup>
: Kill process from command line (CMD)

Example form <sup>[processKill.bat](https://github.com/Yash-777/LearnJava/blob/master/ant/batch/processKill.bat), [NetStart_TaskKill.java](https://github.com/Yash-777/LearnJava/blob/master/src/com/github/os/networks/NetStart_TaskKill.java)</sup>

```cmd
D:\Yash>netstat -ano | findstr 12516
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING       12516
  TCP    0.0.0.0:443            0.0.0.0:0              LISTENING       12516
  TCP    [::]:80                [::]:0                 LISTENING       12516
  TCP    [::]:443               [::]:0                 LISTENING       12516
  
D:\Yash>taskkill /f /pid 6392
 SUCCESS: The process with PID 6392 has been terminated.
```

Find the pid of the process running in the port number (e.g., 8080)
```
netstat -ano | findStr "8080"

tasklist /fi "pid eq 2216"
```

#### [WMIC.exe](https://ss64.com/nt/wmic.html) - Get CPU Information With Wmic 

`WMIC CPU Get /Format:List` [CPU_Cores_JVM.java](https://github.com/Yash-777/LearnJava/blob/master/src/com/github/os/CPU_Cores_JVM.java)

---

> [How to Free TCP/UDP Port on Windows Using netstat and taskkill?](https://helloacm.com/how-to-free-tcp-udp-port-on-windows-using-netstat-and-taskkill/)

> [boot-two-way-ssl-example](https://github.com/Yash-777/boot-two-way-ssl-example)

> [How to check an SMTP connection with a manual telnet session](https://www.port25.com/how-to-check-an-smtp-connection-with-a-manual-telnet-session-2/)

SMTP email in PuTTY - https://superuser.com/a/245145/559653

----

> [ARP](https://www.javatpoint.com/network-layer-protocols) - ARP stands for Address Resolution Protocol.

![](https://static.javatpoint.com/tutorial/computer-network/images/network-layer-protocols.png)

> [NetStart_TaskKill](https://github.com/Yash-777/LearnJava/blob/master/src/com/github/os/networks/NetStart_TaskKill.java)