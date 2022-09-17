# Assignment 3.2 - DNS Uses both UDP and TCP
* Figure out how to run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked.  Provide a screenshot of your command and output similar to the screenshot below.
  * On Kali box
  * Open wireshark, begin a new wireshark session on wg0.
  * Run a default scan against 10.0.5.31, open terminal ```sudo nmap -sT -sU 10.0.5.22 -p 53```
  * After you complete the wireshark, enter udp.port==53 in the filter bar of wireshark
* Deliverable 1.  Run nslookup against 10.0.5.21 using the dns server 10.0.5.22.  Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.
* Deliverable 1: screenshot of wireshark

* Deliverable 2.  Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53.  Provide a screenshot similar to the one below that shows the modified nslookup command and the new packets.  The illustration is also a reminder of why UDP is so efficient.
  * On Kali box
  * Open wireshark,, begin a new wireshark session on wg0.
  * Open terminal ```nslookup -vc 10.0.5.21 10.0.5.22```
  * After you complete the wireshark, enter ```tcp.stream eq 0``` in the filter bar of wireshark
* Deliverable 2: screenshot of nslookup and wireshark

* Deliverable 3.  Change your capture so that you are monitoring eth0 using the same port 53 capture filter.  Repeat the zone transfer from zonetransfer.me from Activity 3.1.  Provide a screenshot showing the tcp stream of this transfer.  (Yes, zone transfers use TCP)
  * Open wireshark, set capture filter to port 53 (just type in port 53), begin a new wireshark session on eth0.
  * Open terminal 
```
dig @8.8.8.8 +short NS zonetransfer.me
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt
```
  * After you complete the wireshark, right click on a tcp entry, select follow, select tcp stream
* Deliverable 2: screenshot of wireshark


