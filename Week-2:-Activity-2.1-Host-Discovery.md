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
* ```sudo fping -c 1 -g 10.0.5.2 10.0.5.50 | cut -d " " -f 1 >> sweep2.txt```
* ```sudo fping -c 1 -g 10.0.5.2 10.0.5.50 | cut -d " " -f 1 sweep2.txt```
* ```you can also do cut -b 1-9 instead of -d...1```
* Deliverable 3: screenshot of fping commands and of cat sweep2.txt

## nmap
* Deliverable 4.  Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  3xecute nmap with this exercise.  Capture traffic on wg0 using Wireshark.  Provide a screenshot of your wireshark output.  
* Open wireshark
    * select wg0 to start packet capture
* open terminal, type the following in the command line
    * ```nmap -sn 10.0.5.21"```
* Deliverable 4: take pic of wireshark results and terminal output

## Deliverable 6.  Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.
* ```sudo nmap -sn 10.0.5.2-50 | grep "report for" | cut -d " " -f 5 >> sweep3.txt```
* Deliverable 6: take screenshot of code and cat sweep3.txt command and output

## Deliverable 8. Tech Journal - Reflections include trials, tribulations and commentary that will be useful to your future self. 
* It took a while to figure out how to save the files to the sweep.txt document and also a bit to figure out how to cut out the extra info in order to only have the IP addresses left. Looking at the language documentation, example code, and using --help really helped




