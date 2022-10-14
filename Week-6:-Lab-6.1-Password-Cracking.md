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

# How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash?  Some lines don't even have a hash.
* dump the last 3 entries in /etc/passwd file to the terminal using tail
  * make sure you are in root
```
tail -n 3 /etc/passwd
```

* As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail. 
```
tail -n 3 /etc/shadow
```

## Deliverable 1.  Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.
* Screenshot of both tail commands
<img width="768" alt="Deliverable 1" src="https://user-images.githubusercontent.com/60114072/193854240-4826fc2a-e938-49d7-a6ab-4cecbea93db1.png">

## Deliverable 2.  Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format.  Explain this.
     * Deliverable 2 Answer: The hashing algorithm used is SHA-512, SHA-512 hashes always start with $6, and the hashes in /etc/shadow start with $6.

# The format of the shadow file, with emphasis on username, algorithm, salt and hash.  
* Copy the two excerpts to a week6 directory on kali and name them etc_passwd.txt and etc_shadow.txt respectively.
* - Make a week6 directory, Make 2 text files wit the respective outputs of both commands
## Deliverable 3.  Examine user Galadriel's shadow entry. Provide a screenshot that shows each explicitly labeled.  Note, you may see a different format between password hashes.  Some explicitly indicate the number of "rounds".
<img width="745" alt="Deliverable 3 1" src="https://user-images.githubusercontent.com/60114072/193857198-7ec94360-2da4-412f-b4da-7c3da3565e1d.png">
  * What is the salt?: The salt is everything between the third and fourth $. The salt is ```$poPWvLT/CfA/sXS/$```
<img width="745" alt="Deliverable 3 2" src="https://user-images.githubusercontent.com/60114072/193860311-5579b3c3-8dd3-47dd-837c-dd3d5a9ea01e.png">
  * What is the hashed salt+password? The hashed salt + password is everything after the fourth $, the hashed salt + password is ```$lHbu1...:7:::```
<img width="745" alt="Deliverable 3 3" src="https://user-images.githubusercontent.com/60114072/193860356-10712b21-708c-46dd-a4c9-2e9c72c9376d.png">

# the use of unshadow
## Deliverable 4.  Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR.  Provide a screenshot showing your results.  
```
~exit out of ssh, two exits, from root and perergin/pippin~
cd week6
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
```

# cracking with john
* Cracking Passwords in a Virtual Machine can be an exercise in frustration.  Generally, the performance of john and hashcat are abysmal.  The following [link](https://docs.google.com/document/d/17-ERdx_iSediJ5KGIssLKTu-MXLyy0Qm1xA8I12Da2Q/edit) describes how to leverage humpty.cyber.local to run your cracks on a decent physical workstation.

```
cd /usr/share/wordlists
ls
gunzip rockyou.txt
cd
cd week6
john unshadowed.txt -wordlist:/usr/share/wordlists/rockyou.txt

```
<img width="758" alt="Deliverable 4" src="https://user-images.githubusercontent.com/60114072/194408781-649dfe04-fda1-4c3c-8999-78395a97b00c.png">

* After using John the Ripper to cracked the passwords, you can view them using the following command
```
john unshadowed.txt --show
```
<img width="556" alt="Deliverable 4 1" src="https://user-images.githubusercontent.com/60114072/194913919-32a7930c-a6a2-4f8e-9466-2c15568c529e.png">

## Deliverable 5.  Let's see if you can reverse engineer the shadow file using python.  We will use peregrin.took's bios hash.
The grayed out area has the plaintext password for gandalf.  Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry.
* Re-ssh into peregrin
```
ssh peregrin.took@10.0.5.21
#pass=28Peregrin
sudo -i
cat /etc/shadow | grep peregrin.took
exit
exit
cat peregrin.shadow.txt 
python3 -c "from passlib.hash import sha512_crypt 
print(sha512_crypt.hash('galadrielarwen111',rounds=1000,salt='qIWlkSUTixsoFc/H'))"  
```
<img width="1117" alt="Deliverable  5 1" src="https://user-images.githubusercontent.com/60114072/194913958-148e2507-c511-474f-8664-3b01f554e933.png">
<img width="965" alt="Deliverable  5 2" src="https://user-images.githubusercontent.com/60114072/194913980-07a54f40-9ba8-4512-b2ea-a8b0d3238f0c.png">

# cracking with hashcat
* Hashcat as a tool is arguably better than JtR. The following syntax is suggested
* cracked hashes will show up in cracked.txt.  the -m indicates the method or algorithm that produced the hash. Run hashcat -h, grepping for 1800 and you will see how that works.  You will be using hashcat against other types of credentials in future.
```
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt 
```
<img width="1054" alt="Deliverable 5 3" src="https://user-images.githubusercontent.com/60114072/194973397-77b264f0-0219-4f99-9863-634ec6b846cc.png">

## Deliverable 6. crack at least one of the hashes using hashcat and show the result in a screenshot similar to the one below (hit s for status).  Again, consider leveraging humpty or your own physical system for this crack.
```
cat cracked.txt
```
* Deliverable 6: cat command
<img width="1023" alt="Deliverable  6" src="https://user-images.githubusercontent.com/60114072/194972965-92ab2a2a-1bdb-49f0-9dc3-679cffd188e6.png">

## Deliverable 7.  Start a text or csv or markdown file similar to the one below. Include your successful guesses from Week 5 as well as the cracks from this week.  We will need this data in our future adventures.  a listing or screenshot of all your acquired passwords.  This type of material is normally called "loot" in hacker parlance. Documenting uncracked hashes is also a great idea.  You may have better luck cracking them as you learn more about your target or decide to crack on a real workstation instead of a kali vm.
* https://github.com/Sarah-F/SEC-335-02-Tech-Journal/wiki/Loot:-Passwords-List-for-Class

## Deliverable 8.  Develop your own password cracking content page within your tech-journal or extend the password guessing content already created.  You can include both tools in this page or create a page per tool.  Provide associated links.
- Document the following:
* How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash?  Some lines don't even have a hash.  (Look at headers)
* The format of the shadow file, with emphasis on username, algorithm, salt and hash.  (Look at headers)
* the use of unshadow. (Look at headers)
* cracking with john. (Look at headers)
* cracking with hashcat. (Look at headers)
* Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program.Find a good reference that relates the code in the shadow file ($ or other) to the algorithm.  Link to that.
  * https://www.cyberciti.biz/faq/understanding-etcshadow-file/

## Deliverable 9.  As always, reflect on this lab and any challenges or areas you are not clear on.  What do you think about password generators and managers now?
* The most challenging part about the lab is the long wait for commands like John the Ripper to finish executing. I like password managers and use one myself, it makes life easier remembering one password instead of a bunch of passwords.




