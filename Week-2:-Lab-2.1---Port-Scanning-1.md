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
* Code for script, do in terminal (code is in link)
```nano portscanner.sh```
```
https://github.com/Sarah-F/SEC-335-02-Tech-Journal/blob/main/Week%202/Lab%202.1%20Port%20Scanning%201/portscanner.sh
```
* Deliverable 2.  Execute your script (demo your enhancements as well), provide a source code listing (also upload this to your technical journal).  Capture a screenshot of your program run similar to the one below.
```sudo bash ./portscanner.sh sweep3.txt portList.txt``` # do this command to run bash script
```cat ps_results.txt```

* Deliverable 3.  So, you notice we target the file /dev/tcp/thehostip/thetcpport.  Can you find this file in kali?  Break out our friend google and see if you can find out what is going on.  Briefly explain what you discover.
  * The /dev/tcp/[host]/[port] command makes bash open a tcp connection to the specified host and port. This command allows you to do things like read and fetch information from various places, including the internet. It allows you to perform a port scan and download a file as well.
  * https://andreafortuna.org/2021/03/06/some-useful-tips-about-dev-tcp/ 

## Nmap
* Nmap default scan
  * Begin a new wireshark session on wg0.  Run a default scan against 10.0.5.31, open terminal ```sudo nmap 10.0.5.31```
* Deliverable 4.  Provide a screenshot showing your nmap output (I included terminal ouput as well)

* Deliverable 5, find another open port, create the appropriate display filter and submit a screenshot similar to the example (but with another port).
  * Begin a new wireshark session on wg0.  Run a default scan against 10.0.5.31, open terminal ```sudo nmap 10.0.5.31 -p 443```
  * After you complete the wireshark, enter ```tcp.port==43``` in the filter bar of wireshark
* Nmap a single port
  * Restart a new wireshark capture and clear any display filters.  Run the following command: ```sudo nmap 10.0.5.31 -p 3389```
* Look for traffic to and from port 3389.  Anything else is part of the default host discovery process.
* Run the same command without sudo ```nmap 10.0.5.31 -p 3389```

* Deliverable 6.  Describe the difference in the two wireshark captures
  * Without sudo, we send an ack back to the server, completing the TCP handshake. When using sudo, the TCP we do not send an ack back to the server, therefore the TCP handshake doesn’t get completed.

## Limiting nmap's host discovery with -Pn
* Deliverable 7.  Add the -Pn flag and provide a wireshark display.  With no display filter, you should have a total of 3 packets and evidence of a simple SYN scan similar to the one below.
  * Start a new wireshark capture and clear any display filters.  Run the following command in terminal: ```sudo nmap -Pn 10.0.5.31 -p 3389```, make sure nothing is in the filter bar





    








