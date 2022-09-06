# Lab 2.1 Activity 2.1 Host Discovery
## with bash - single host single port

* open kali box, using viewportal and chrome remote desktop
* Open wireshark
    * select wg0 to start packet capture
        * type ```icmp`` in search bar
* open terminal, type the following in the command line
    * ```ping 10.0.5.21"```
Deliverable 1: take pic of wireshark results

## Deliverable 2.  Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

Collaborated with Bryan
* CODE to make sweep.txt
```nano sweep.sh```
```
#!/bin/bash

for ip in $(seq 2 50); do 
    ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ";" &
done
--save file--, xy
```
```bash sweep.sh > sweep.txt```
* to find file on desktop click home, click champuser
## Deliverable 2: ```cat sweep.sh``` ```sweep.txt```

## fping
* Deliverable 3.  Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.
* sudo fping -c 1 -g 10.0.5.2 10.0.5.50 >> sweep2.txt

cut everything after semicolon

