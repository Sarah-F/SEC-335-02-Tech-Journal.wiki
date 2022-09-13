# Class Activity 3.1 DNS Enumeration

## DNS Enumeration using bash
* 💡DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information.
* In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS. 
  * nano portscanner.sh 
https://github.com/Sarah-F/SEC-335-02-Tech-Journal/blob/main/Week%203/portscanner2.sh (github link to bash file)
  * bash portscanner2.sh 10.0.5 53 >> dns-servers.txt
  * cat dns-servers.xt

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

