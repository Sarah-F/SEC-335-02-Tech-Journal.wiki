# Lab 2.2 - Port Scanning 2

* Ususal:
  * Viewportal, Open chrome, log into class email, chrome remote desktop, open kali box
  * Open another chrome tab, vcenter01.cyber.local

* In vcenter, open windows box
* Create admin user, delete champuser
  * Open settings, accounts, family and other users, add user, follow wizard, change account type, make account and admin acct
  * Go to control panel, select use accounts, manage accounts, change accounts, make champuser not an admin then delete champ user 

## ICMP and Windows 10
* Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your * IP addresses).  Provide screenshot(s) similar to the one below that show:
  * Determine your Windows 10 IP address (.131 in the example)
    * In win10 box, open command prompt, run as admin,```ipconfig``` or ```hostname -I``` (you can use both the get the ip address, ipconfig gives you subnet mask and default gateway as well)
  * Ping Windows 10 from Kali (it should fail)
    * In kali box, open terminal ```ping -c1 10.0.17.137```
  * Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!
    * In win10 box, open command prompt ```ping -c 1 10.0.17.106```
  * Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address
    * Open wireshark, in filter bar in middle of page type ```host 10.0.17.137```, Begin a new wireshark session on eth0. 
  * nmap against tcp/9999
    * Begin a new wireshark session on eth0. Run a scan against 10.0.17.137, open terminal ```sudo nmap 10.0.17.137 -p 9999```
  * results indicate filtered
  * display your wireshark capture, there should be an ARP request (this is how the host was found, not ICMP!)
* Deliverable 1. Screenshot of everything
* 💡Filtered does not necessarily mean open.  It could be open but "filtered" by a firewall.  In the example nmap doesn't actually doesn't know.  TCP/9999 is active on our windows 10 host at all.  In fact the only reason the host is reported up at all is that layer 2 connectivity is allowed in the form of ARP.  We can ARP because there is no layer 3 device separating kali and windows.

## Nmap Service Identification
* Nmap uses a simple text file to make an initial guess as to the service.  As you see above port 9999 is associated with the abyss services.  Don't read too much into that.

## Remote Desktop
* Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.  Show the nmap command and results similar to the one below.(make sure to document this in your tech journal)
  * In win10 box, Open powershell with admin privilages, run the following two lines of code
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/
  * IN Kali box, open terminal, ```sudo nmap 10.0.17.137 -p 3389```
* Deliverable 2: screenshot of nmap command

* Deliverable 3.  On Kali, make sure remmina is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.
  * On kali box, Install remmina
```
sudo apt-get update
sudo apt-get install remmina
```
  * After install click on search bar icon (top left hand corner) and open remmina, enter your windows ip address in RDP bar (10.0.17.137), log in window will pop up, enter user and pass (there is no domain)
* Deliverable 3: Screenshot of RDP

## Version Detection
* nmap can go the extra mile and attempt to get specific version information on a system.  Let's try a couple techniques against the RDP port.
* Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -sV -p 3389```
* Deliverable 4: screenshot of nmap command


## OS Detection, Version Detection, Script Scanning and traceroute
* Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -A -p 3389```
* Deliverable 5: screenshot of nmap command

* Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -p 1-6000```
* Deliverable 6: screenshot of nmap command

## More open ports
* Turn on file and print sharing
  * On win10 box
  * Go to Control Panel > Network and Internet, Network and Sharing Center > Change Advanced Sharing Settings
    * Click the drop down menu next to private, turn on file and printer sharing, save changes

* Deliverable 7, Rescan ports 1-6000.  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -p 1-6000```
  * This didn't work, to fix, open win10, open command prompt, run as administrator, tried this command to deal with firewall issues and it worked ```netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes```
https://www.tenforums.com/tutorials/49753-turn-off-file-printer-sharing-windows-10-a.html
* Deliverable 7: screenshot of nmap command

* Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -sV -p 135,139,445,3389```
* Deliverable 8: screenshot of nmap command

* Deliverable 9.  Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan.  Provide a screenshot showing your command and output similar to the one below.  You will notice we have smb and netbios related information.
  * In Kali box, open terminal, ```sudo nmap 10.0.17.137 -A -p 135,139,445,3389```
* Deliverable 9: screenshot of nmap command





