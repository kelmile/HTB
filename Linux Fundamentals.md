**LINUX FUNDAMENTALS**


cybrary@ip-10.191.20.113:~/Desktop$



user@hostname:current-directory$



how to check:

whoami

hostname

pwd

id (display the user and group ID's for your account.)

\- id 1000 (non-root user account)







cd .. (back)

cd ~ (home)
cd - (jump to previous directory)
cd ../.. (root)



ls

ls -R (lists all files under the dir)

ls -l (long list)

&nbsp;- leading d means that the object is a directory and a 

&nbsp;- leading - indicates a file.


ls -l -i (shows the index of the files as well)
ls -lt (sorts by the modification time)
ls -a (shows hidden files)



file <samplefile> (shows file type)



touch <file1.txt file2.txt file3.txt> (creates files)

echo "This is file 1" >> file1.txt 

&nbsp;">>" means append (add to), 

&nbsp;">" means overwrite.



cat file1.txt (print) 



mkdir

cp file1.txt Desktop/ (copy's file to a dir)

mv file1.txt Desktop/ (moves file to a dir)

mv file1.txt Happy.moo (renames)

mv Happy.moo Documents/file3.txt (move and renames)

rm -i file1.txt (deletes) 

rm file1.txt (deletes permanently, no recycle bin)







**base64 /dev/urandom | head -c 1M > abigfile.txt**

/dev/urandom - (creates a massive file of random characters)



base64 - (turns that massive file into base64. This ensures that all the characters in the file 	are printable.)



head -c 1M - (chops off the first 1MB of the file)



> abigfile.txt - (overwrite redirector ( > ) then sends the 1MB worth of text to a file called 			abigfile.txt)



<commands to open a big file>

**more abigfile.txt**

**less abigfile.txt**


**locate *.txt**
* finds all txt files

**find / -name "more" 2>/dev/null**
* looks for all directories and files called "more" starting at the root directory (/)

* Note: The ***2>/dev/null*** command line argument tells Linux to redirect (>) any errors (2) to a black hole (/dev/null). This command suppresses error messages and makes the output more useful.



**find . -name "*.txt"** 

* finds all files with a .txt extension in the current directory and all subdirectories

**find / -type f -name "*.conf" -size +25k -size -28k -newermt 2020-03-03 2>/dev/null**
* specify's the size to be <25k & >28k and created on 2020-03-03

**find /etc/ -name shadow 2>/dev/null > results.txt**
* redirects your finings to the file results.txt

**find /etc/ -name shadow 2> stderr.txt 1> stdout.txt**
* redirects the errors to stderr.txt and the output or result to stdout.txt


**dpkg -l | grep -c 'ii'**
dpkg -l - lists all pkgs
grep -c - counts
grep 'ii' - specify's only installed pkgs

**grep -r "This"**
* finds all files containing the text "This”. 

**grep -v "ii"**
* finds all pkgs that are not installed (invert list)

**cat /etc/passwd | grep -v "false\|nologin" | cut -d":" -f1**
* finds lines that dont have "false\|nologin" splits it into fields and chooses the first field

**cat /etc/passwd | grep -v "false\|nologin" | tr ":" " " | awk '{print $1, $NF}'**
* displays the output in tabular form and chooses which columns to print

**cat file1 | sort** 
* sorts the list of words in file1 in an alphabetically order.


**cat file1 | sort | uniq**
* sort list and remove duplicates


**cat file1 | wc**

* wc stands for word count. the cmd counts the files words, lines \& characters
* i.e.  *cat file1 | wc -w (words only), cat file1 | wc -l (lines)*

**systemctl list-units --type=service**
* lists all services running in the system 


**http-server -p 8080**
* Starts an http server on port 8080 using "npm"

**php -s 127.0.0.1:8080**
* Starts http-server on localhost using "php"

**fdisk**
* Linux tool which allows us to create, delete, and manage partitions on a drive

i.e 
*fdisk -l*

**Mount**
To mount a file system, we can use the mount command followed by the device name and the mount point. 
E.g. to mount a USB drive with the device name **/dev/sdb1** to the directory **/mnt/usb**, we would use the following command:

*$ sudo mount /dev/sdb1 /mnt/usb*

**Unmount**
*$ sudo umount /mnt/usb*


**NETWORK CONFIGURATION**

*ifconfig* 
- allow us to view and configure our system's network interfaces.

*sudo ifconfig eth0 up*
- Activate Network Interface

*sudo ifconfig eth0 192.168.1.2*
- Assign IP Address to an Interface

*sudo ifconfig eth0 netmask 255.255.255.0*
- Assign a Netmask to an Interface

*sudo route add default gw 192.168.1.1 eth0*
- Assign the Route to an Interface


*sudo vim /etc/resolv.conf*
- */etc/resolv.conf* is a text file containing the system’s DNS information.

*sudo nano /etc/network/interfaces*
- edit network interfaces

*sudo systemctl restart networking*
- Restarts networking services.

**Network Access Control**

- NAC is a security system that ensures that only authorized and compliant devices are granted access to the network, preventing unauthorized access, data breaches, and other security threats. 

- The following are the different NAC technologies that can be used to enhance security measures:
    - Discretionary access control (DAC)
    - Mandatory access control (MAC)
    - Role-based access control (RBAC)


**Troubleshooting**

Network troubleshooting is an essential process that involves diagnosing and resolving network issues

Some of the most commonly used tools include:



* Ping -  is a command-line tool used to test connectivity between two devices. 
i.e. *ping 8.8.8.8*

* Traceroute - a tool which traces the route packets take to reach a remote host
i.e. *traceroute www.inlanefreight.com*

* Netstat - a tool used to display active network connections and their associated ports. 
i.e. *netstat -a*

* Tcpdump
* Wireshark
* Nmap


**Hardening**
Several mechanisms are highly effective in securing Linux systems in keeping our and other companies' data safe. 
Three such mechanisms are **SELinux**, **AppArmor**, and **TCP wrappers**.

*TCP wrappers* - are a host-based network access control tool that restricts access to network services based on the IP address of incoming connections. 

*AppArmor* - is a MAC system that controls access to system resources and applications

*Security-Enhanced Linux (SELinux)* - is a mandatory access control (MAC) system integrated into the Linux kernel. It provides fine-grained control over access to system resources and applications by enforcing security policies.



**Remote Desktop Protocols in Linux**
Two of the most common protocols for this type of access are:

   *Remote Desktop Protocol (RDP)*: Primarily used in Windows environments. RDP allows administrators to connect remotely and interact with the desktop of a Windows machine as if they were sitting right in front of it.

    *Virtual Network Computing (VNC)*: A popular protocol in Linux environments, although it is also cross-platform. VNC provides graphical access to remote desktops, allowing administrators to perform tasks on Linux systems in a similar way to RDP on Windows.

- *XServer*
- *XDMCP*
- *VNC*

**VNC**
- Virtual Network Computing (VNC) is a remote desktop sharing system based on the RFB protocol that allows users to control a computer remotely

