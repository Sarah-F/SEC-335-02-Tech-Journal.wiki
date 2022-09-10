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
  * Open powershell with admin privilages, run the following two lines of code
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/