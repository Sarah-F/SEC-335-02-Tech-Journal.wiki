# Lab 10.1 - Linux - Permission Vulnerabilities

* note: created week10 folder

## suid programs
* 💡The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.

```sudo nano effective_user.c```
```
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;
 
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {  puts ("Error");
     exit (EXIT_FAILURE);
  }
}
^x,y
```
## Deliverable 1.  Using the code above, create a file called effective_user.c and compile and execute the file as a normal user and using sudo.  Provide a screenshot similar to the one below.
```
ls
gcc effective_user.c -o effective_user
./effective_user
sudo ./effective_user
```
<img width="380" alt="Deliverable 1" src="https://user-images.githubusercontent.com/60114072/201815253-220d5b37-f4fd-4ad0-8324-95b3361c0f76.png">

## Deliverable 2.  What are the octal (numeric) permissions of the effective_user program?  Using ls -l you should be able to calculate these permissions, you can also use the "stat" program as a shortcut.  Remember r=4,w=2, x=1, and "-" is a 0
* 💡The octal code is not intuitive.  The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root).  This makes sense because when a normal user changes their password the /etc/passwd and /etc/shadow files must be changed.  Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied).
```
ls -l effective_user

ls -l /usr/bin/passwd
stat /usr/bin/passwd
```
<img width="599" alt="Deliverable 2" src="https://user-images.githubusercontent.com/60114072/201968583-2cca63ca-a92e-4faf-be0b-bd5a528bf4e4.png">

## Deliverable 3.  Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root.  Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user.  Provide a screenshot similar to the one below:
```
sudo chown root:root effective_user 
ls -l
sudo chmod u+s effective_user
./effective_user
```
<img width="572" alt="Deliverable 3" src="https://user-images.githubusercontent.com/60114072/201969020-351b2dc4-0def-4630-90e6-7320822a53b3.png">

## Deliverable 4. Hit the internet and find a means to search for suid programs across your kali system.  Do so as a normal user as this is a privilege escalation technique you might use.  Make sure to document this.  You will need to deal with permissions errors by piping those to /dev/null.  Provide a screenshot showing your command and listing similar to that below.  Your own sudo program should be in the list.
(search term: suid privilege escalation)
* https://medium.com/go-cyber/linux-privilege-escalation-with-suid-files-6119d73bc620#:~:text=Definition%3A%20SUID%20(Set%20owner%20User,Unix%20system%20called%20privilege%20escalation.
* https://www.hackingarticles.in/linux-privilege-escalation-using-suid-binaries/
```
find / -perm -u=s -type f 2>/dev/null
```
<img width="396" alt="Deliverable 4" src="https://user-images.githubusercontent.com/60114072/201817288-fb3c3eaf-6944-4a1b-b65a-69bc04f3304d.png">

## Deliverable 5.  A suid program has been hidden on rocky (10.0.17.200).  Please hunt it down.  Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.
```
ssh sarah.fornaldes@cyber@10.0.17.200
find / -perm -u=s -type f 2>/dev/null
exit
```
<img width="585" alt="Deliverable 5" src="https://user-images.githubusercontent.com/60114072/201956793-d8a7f06a-a18d-4c78-a9cb-a2a3e2f62456.png">

## rwx errors
## Deliverable 6.  Consider the following screenshot.  This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem.  Create such a file, and figure out how to find it.  Show your command.
* NOTE: When you do chmod o+w, when you do find -o=w, this works for all find commands, look at deliverable 3 and 4 u+s -> -u=s
```
sudo nano /etc/test.txt
^x,y (makes file, don't put anything inside)
ls /etc/test.txt
sudo chmod o+w /etc/test.txt
find /etc/test.txt -perm -o=w -type f 2>/dev/null
```
<img width="450" alt="Deliverable 6" src="https://user-images.githubusercontent.com/60114072/201962845-407f460f-f613-4906-91c2-4656e6bdb8f8.png">

Deliverable 7.  A world writable file has been hidden on rocky.  Please hunt it down.  Provide a screenshot that shows the command and file found.  It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)
* https://www.baeldung.com/linux/find-exclude-paths
```
ssh sarah.fornaldes@cyber@10.0.17.200
find / -not -path '*/sys/*' -not -path '*/proc/*' -type f -perm -o=w 2>/dev/null
exit
```
<img width="582" alt="Deliverable 7" src="https://user-images.githubusercontent.com/60114072/201967437-b44d453b-b8d8-4ceb-a3ac-d3462e865821.png">
