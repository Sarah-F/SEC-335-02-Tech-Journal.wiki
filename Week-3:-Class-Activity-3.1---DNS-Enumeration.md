# Class Activity 3.1 DNS Enumeration

## DNS Enumeration using bash
* 💡DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information.
* In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS. 
* In kali, in terminal, do the following
  * nano portscanner.sh 
  * https://github.com/Sarah-F/SEC-335-02-Tech-Journal/blob/main/Week%203/Class%20Activity%203.1%20DNS%20Enumeration/portscanner2.sh
  * bash portscanner2.sh 10.0.5 53 >> dns-servers.txt
  * cat dns-servers.txt

* Deliverable 1.  Provide a screenshot of your /24 port scan against 10.0.5.0/24 similar to the one below.
  *  Screenshot of bash and cat command

## Organizing our Source Code
* In addition to writing a lot of wiki content, we will be generating code.  Organize your source code repo by:  
* Cloning your repository on kali.  This is done via git pull.  See [Protip 2.1 - Using Git on Kali](https://drive.google.com/file/d/1y0iyWx-P1q6q15HjSm6xXo03RIUc1PtE/view?usp=sharing)
* Creating an organized directory structure for code as opposed to wiki content (1)
* Saving any code written in weeks 1 and 2 and 3 to this directory structure and authoring new content within your local repository.
* Add new content to your local repo (2,3)
* commit changes locally (4)
* push changes to your github based repo(5).  Here is a sample transaction.
* See your latest git submission on github (6)

* in Kali, do the following
```
sudo apt-get install git
git status
```
* In Chrome do the following:
  * Open Github, Go to settings, Click SSH and GPG keys, Click New SSH key, title: sec335-public-key (DO NOT CLICK ADD SSH KEY YET)
* In kali, do the following
  * 
```
ssh-keygen
  #click enter for all settings
cd .ssh
cat *.pub
```
* Copy the output of the cat command and go back to github and paste it into the box called key in the github keygen page, click add ssh key
* Go to the SEC-335-02-TechJournal page, click the green code button, click ssh, copy the link in the box
* Go back to Kali,  in terminal
```
cd
mkdir sec335
git clone [link copied from above]
  #must click yes
ls
cd sec335
cd SEC-335-02-Tech-Journal
cd 'Week3'
cd 'Class Activity 3.1 DNS Enumeration'
#echo test > test.txt
cp ~/'Week 3/dns* .
ls
git add .
git config --global user.email sfornaldes@gmail.com
git config --global user.name "Sarah-F"
git commit -m "week 3 dns servers"
git push
```

## Deliverable 2.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your /24 port scanner.



## DNS Reverse Lookup
* Go ahead and ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found.  We are going to attempt a zone transfer. This won't work because it is a secured DNS server.
  * In Kali, in terminal, enter the following line of code ```dig axfr 10.0.5.22```
* Now, let's try a reverse lookup.  Take a look at the following nslookup command.  We can force nslookup to use a specific dns server (2) to lookup a host (1)
  * In Kali, in terminal, enter the following line of code ```nslookup 10.0.5.21 10.0.5.22```

* Deliverable 3.  Write a script that takes a network prefix and a specific dns server in which to perform a lookup.  Assume a /24 network.  Provide a screenshot similar to the one below showing the program run.
* In kali, in terminal, do the following
  * nano dns-resolver.sh 
  * https://github.com/Sarah-F/SEC-335-02-Tech-Journal/blob/main/Week%203/Class%20Activity%203.1%20DNS%20Enumeration/portscanner2.sh
  * bash ./dns-resolver.sh 10.0.5 10.0.5.22
* Deliverable 3: screenshot of bash command

* Deliverable 4.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your dns resolver.

## using nmap
* Deliverable 5.  Use nmap to find your DNS servers.  Figure out how to:
  * skip host discovery
  * use a grepable output to send results to dns-servers2.txt
  * only scan for a single tcp port across 10.0.5.0/24
  * only report "open" ports
  * see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups.
* Provide a screenshot similar to the one below that shows the nmap run and output as well as the parsing of dns-servers2.txt
* In kali, in terminal
#* this is where dns-servers2.txt is created
```
sudo nmap 10.0.5.0/24 -Pn -p 53 --open -oG dns-servers2.txt
cat dns-servers2.txt | grep -v "Nmap" | cut -d " " -f 2 | sort -u
```
* Deliverable 5: screenshot of sudo nmap and cat commands

## reverse lookup with nmap
* Deliverable 6.  The following nmap command will use -sL (list targets) while specifying a dns server.  See if you can do some magic with grep and cut or awk to produce output similar to the one below.  Provide a screenshot showing your modified nmap run.  Note, you may have different hosts listed as our target environment changes and grows over time.
* In kali, in terminal
```
sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep ".org" | cut -d " " -f 5,6  
```
* Deliverable 6: screenshot if nmap command

## zone transfer
* Refer to the following site:  https://digi.ninja/projects/zonetransferme.php.  The documentation is simply outstanding.
* This security researcher has kindly set up a weak dns server that allows zone transfer.  We will use the following commands to see what a successful zone transfer looks like.

### find the name servers.
* in Kali, run the following commands
```dig @8.8.8.8 +short NS zonetransfer.me```
* 💡Note, in some of the later versions of Kali, you need to hunt down the name servers within very verbose output.
### attempt the zone transfer
```
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt
```
### some parsing of zt.txt
```cat zt.txt | awk {'print $1"\t\t\t"$5'} | grep -v ";"```

* Deliverable 7.  zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address.  Provide a screenshot similar to the one below.  Note, the screenshot below is not quite perfect as not every host has an IP address.
```cat zt.txt| grep -E  "([0-9]{1,3}[.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"```
* Deliverable 7: screenshot of cat command


