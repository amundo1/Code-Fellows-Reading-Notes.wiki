## Reading Class 03

**What is a BIOS?**
1. What is the BIOS?
* The BIOS is the Basic Input / Output System responsible for initializing hardware, locating the operating system and loading the operating system into Random Access Memory (RAM) during the Boot process

2. Use analogies from your previous background to explain what happens during the booting process?
* Receive mission (CPU initializes), Crew Chiefs inspect equipment and verify systems are GO using checklists and SOPs (BIOS initializes Hardware and perform system checks in accordance with instructions stored in CMOS). Pilots confirm status of aircraft and environmental conditions and continue to monitor as they begin transporting people and equipment from pick up zone to landing zone (information/requests/Tasks delivered to and from hardware from OS and OS continues to monitor system status)

3. What is the “Power On Self Test”?
* The Power On Self Test (POST) is an initial diagnostic test that is performed upon boot.

4. What is the CMOS?
* Complementary Metal-Oxide Semiconductor; a component that contains the BIOS configuration

5. What is the CMOS battery?
* a small battery that allows the CMOS to maintain its memory



## Reading Class 04

1. What is Ubuntu?
* An Linux Operating System Distribution

2. Why would you choose to install the LTS version over regular Ubuntu releases?
* LTS or Long Term Support denotes that the LTS version is supported for 5 years. The regular version is released every 6 months and only supported for 9 months 

3. What is the Ubuntu GNOME Shell?
* GNOME Shell is the graphical interface. It is how the how the desktop environment is organized. 

4. How do I install software from the command line?
* type apt-get then the software name to install from the commandline.

## Reading Class 05


1. Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. Why are these still used today, when we have graphical interfaces?
* Shell, Terminal, CLI and Command Prompt are synonymous and are used in reference to the text interface to a computer. Coming from the historical context where large mainframe computers had terminals for users to interface with the machine with a screen and keyboard. Still widely used today, a systems command line interface provides a light weight, resource sparing, quick and efficient way to interact with programs.


2. What are the commands to change directories, list the file’s contents and rename/move files? (Each of these tasks required its own program or command: one to change directories (cd), another to list their contents (ls), a third to rename or move files (mv), and so on.)
* Described as a shell, the command line interface provides a single access to these "programs" / commands.


3. What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
* Relative path is dependent on current working directory and can only access related directories; Absolute paths follow the full path regardless of current working directory. "~" (starting from home directory) and "/" (starting from root directory) denote absolute paths.


4. Explain what Linux is, using anything except English.


![](https://aaronallen.wpenginepowered.com/wp-content/uploads/2011/04/Menu-Design-Dollar-Signs.jpg)
![](http://serversreview.net/wp-content/uploads/2013/11/different-operating-system-vectores.png)


## Reading Class 06


1.      What makes the Linksys WRT54GL famous?
 * It's reliability, brand recognition and ability to load open source firmware

2.     Given it’s age, why do people continue to buy the Linksys WRT54GL?
* It's reliability, brand recognition and ability to load open source firmware

3.     What does the “WRT54GL” stand for in the name?
* Third-party tools like DD-WRT and OpenWrt

4.     What did Linksys sell before routers?
* Home networking kit with a 5-port switch and two LAN cards.

5.     When did Linksys preview their first consumer router?
* November 1999

6.     Who suggested to name it a “router”?
* Bill Gates

7.     What happened when Cisco replaced the Linux-based firmware with the VxWorks platform?
* It very difficult to flash with open source firmware. Protest and lawsuit ensued that caused Cisco to revert. 
 
8.     Why doesn’t the WRT54GL model need to be modified to abide by the new FCC rules?
* FCC rules affect only the 5GHz band

9.     Does the WRT54GL model still get updates from Linksys?
* Yes


## Reading Class 07

### SSH

1. What is the Secure Shell (SSH) Protocol?
* "The SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption. It is a secure alternative to the non-protected login protocols (such as [telnet](https://www.ssh.com/ssh/telnet), rlogin) and insecure file transfer methods (such as [FTP](https://www.ssh.com/ssh/ftp/))."

(Tatu Ylonen: SSH - Secure Login Connections over the Internet. Proceedings of the 6th USENIX Security Symposium, pp. 37-42, USENIX, 1996.)

2. What are the typical uses of the SSH protocol?

"
*    providing secure access for users and automated processes

*    interactive and automated file transfers

*    issuing remote commands

*    managing network infrastructure and other mission-critical system components.
"

(Tatu Ylonen: SSH - Secure Login Connections over the Internet. Proceedings of the 6th USENIX Security Symposium, pp. 37-42, USENIX, 1996.)


3. How does the SSH protocol work?
* "The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server."

4. How is the data kept safe when transmitted between the SSH client and server?
* "The traffic between the communicating parties is protected with industry standard strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm))."



5. What is SFTP?
* "The [SFTP (SSH File Transfer Protocol)](https://www.ssh.com/ssh/sftp/) is probably the most widely used secure file transfer protocol today. It runs over SSH, and is currently documented in

[draft-ietf-secsh-filexfer-02](https://www.ssh.com/hubfs/SSH%20Academy/draft-ietf-secsh-filexfer-02)"



(Tatu Ylonen: SSH - Secure Login Connections over the Internet. Proceedings of the 6th USENIX Security Symposium, pp. 37-42, USENIX, 1996.)


### RDP


1. What is Windows Remote Desktop Connection?
* The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it. 

2. What is RDP?
* The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location.

3. What is the RDP port number?
* TCP/UDP port 3389



## Reading Class 08

1. What is an ISO File?
* "An ISO file, often called an ISO image, is a single file that's a perfect representation of an entire CD, DVD, or BD. The entire contents of a disc can be precisely duplicated in a single ISO file."

2. How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
* The most common way to make use of an ISO file is to burn it to a CD, DVD, or BD disc. 

3. How do you create an ISO file?
* Utilize a program to create and ISO file from a collection of files

4. How do you mount an ISO file?
* "Mounting an ISO file is usually as simple as opening the file with something called a "disc emulator" and then choosing a drive letter that the ISO file should represent. "


[source](https://www.lifewire.com/iso-file-2625923)




## Reading Class 09


1. What is the Command Prompt?
* Windows Command Line Interpreter

2. How do I access the Command Prompt?
* Open Command Prompt from application menu or Run CMD

3. What are some of the most commonly used commands?

* chkdsk 
* copy 
* ftp 
* del
* format
* ping
* attrib
* net
* dir
* help
* shutdown

4. What is Windows Power Shell?
* "Windows PowerShell, an advanced command line interpreter available in recent Windows versions, supplements the command executing abilities available in Command Prompt. Windows PowerShell may eventually replace the Command Prompt in a future version of Windows."

5. What is Windows Terminal?
* "Windows Terminal is another Microsoft-approved way of using Command Prompt and PowerShell within the same tool. Terminal has replaced Command Prompt in Windows 11."



