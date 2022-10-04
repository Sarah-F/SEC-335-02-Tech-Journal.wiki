# Lab 6.1 Cracking Linux Passwords with JtR and Hashcat
* 💡Ok, we've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system.  There are several tools we can use.  This lab will continue our adventures against bios.shire.local (10.0.5.21).

* Figure out how to download the seclists package to kali, this may take some time.
```sudo apt-get install seclists```
* Investigate /usr/share/seclists and spend some time exploring the Passwords/Common-Credentials sub-directory.  Trying some shorter wordlists is probably a good idea before passing in the entire rockyou.txt file to a tool.
```
cd /usr/share/seclists
ls
cd Passwords
cd Common-Credentials
ls
cd
```

* Now, one of the password guessing victims from last week has a bit more privilege on bios.shire.local than the other users.  If you've not cracked that user,  do so (you may ask a neighbor what wordlist they used).  Leverage that account to become root on 10.0.5.21.  When you login as a user, it is a good idea to see what groups they are in.  Please don't perform any destructive actions on bios or change any passwords.
* 💡You can do this with the id command.  On RHEL, member's of the wheel group are a good bet while on debian, members of the sudo group have elevated privileges.
```
ssh peregrin.took@10.0.5.21
#pass=28Peregrin
id
sudo -i
```

* dump the last 3 entries in /etc/passwd file to the terminal using tail
  * make sure you are in root
```
tail -n 3 /etc/passwd
```

* As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail. 
```
tail -n 3 /etc/passwd
```

* Deliverable 1.  Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.
* Screenshot of both tail commands
<img width="768" alt="Deliverable 1" src="https://user-images.githubusercontent.com/60114072/193854240-4826fc2a-e938-49d7-a6ab-4cecbea93db1.png">

* Deliverable 2.  Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format.  Explain this.
  * The hashing algorthim used is SHA-512, SHA-512 hashes always start with $6, and the hashes in /etc/shadow start with $6.

* Copy the two excerpts to a week6 directory on kali and name them etc_passwd.txt and etc_shadow.txt respectively.
* Make a week6 directory, Make 2 text files wit the respective outputs of both commands
Deliverable 3.  Examine user Galadriel's shadow entry. Provide a screenshot that shows each explicitly labeled.  Note, you may see a different format between password hashes.  Some explicitly indicate the number of "rounds".
<img width="745" alt="Deliverable 3 1" src="https://user-images.githubusercontent.com/60114072/193857198-7ec94360-2da4-412f-b4da-7c3da3565e1d.png">
  * What is the salt?: The salt is everything between the third and fourth $. The salt is ```$poPWvLT/CfA/sXS/$```
<img width="745" alt="Deliverable 3 2" src="https://user-images.githubusercontent.com/60114072/193860311-5579b3c3-8dd3-47dd-837c-dd3d5a9ea01e.png">
  * What is the hashed salt+password? The hashed salt + password is everything after the fourth $, the hashed salt + password is ```$lHbu1...:7:::```
<img width="745" alt="Deliverable 3 3" src="https://user-images.githubusercontent.com/60114072/193860356-10712b21-708c-46dd-a4c9-2e9c72c9376d.png">

Deliverable 4.  Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR.  Provide a screenshot showing your results.  
```
~exit out of ssh, two exits, from root and perergin/pippin~
cd week6
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
```

Cracking Passwords in a Virtual Machine can be an exercise in frustration.  Generally, the performance of john and hashcat are abysmal.  The following [link](https://docs.google.com/document/d/17-ERdx_iSediJ5KGIssLKTu-MXLyy0Qm1xA8I12Da2Q/edit) describes how to leverage humpty.cyber.local to run your cracks on a decent physical workstation.

```
cd /usr/share/wordlists
ls
gunzip rockyou.txt
cd
cd week6
john unshadowed.txt -wordlist:/usr/share/wordlists/rockyou.txt


```

```
ssh sarah.fornaldes@cyber@192.168.3.123
nano shadow.txt
hashcat -n 1800 -a 0 -0 cracked.txt shadow.txt /usr/share/wordlists/rockyou.txt

```

