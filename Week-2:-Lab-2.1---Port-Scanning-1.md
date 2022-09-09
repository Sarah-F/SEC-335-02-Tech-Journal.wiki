# Lab 2.1 Port Scanning
## with bash - single host single port
* open vcenter02.cyber.local

* open kali box, using viewportal and chrome remote desktop
* Open wireshark
    * select wg0
        * type ```tcp.port==80``` in search bar
* open terminal, type the following in the command line
    * ```bash -c "echo >/dev/tcp/10.0.5.21/80"```
Deliverable 1: take pic of wireshark results

## Multi host and multi port
* Creating a list of targets (you can use sweep.txt should you wish) shown in 1.
* Create a short  list of popular tcp ports (exhaustive scans do take time)
    * Create a new file in the champuser folder, call it portList.txt and add the following ports on separate lines:20,21,22,23,25,26,53,80,110,119,123,143,151,161,194,443,445,3389,8080
* Recreate the script shown in 3.  Collaborate with your teammates and add enhancements such as error checking, parameter and option checking and output enhancement (in its current state it provides csv output).  Make sure to give credits in your code with a few comments.
* Code for script, do in terminal
```nano portscanner.ssh```
```
#!/bin/bash

hostfile=$1
portfile=$2
echo "host,port"
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
  done
done
^x^y
```
* Deliverable 2.  Execute your script (demo your enhancements as well), provide a source code listing (also upload this to your technical journal).  Capture a screenshot of your program run similar to the one below.
```./portscanner.sh sweep3.txt portList.txt```








