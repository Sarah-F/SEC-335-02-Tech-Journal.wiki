# Assignment 5.1 - Breaking into Kali


* Restart Kali Linux box
* press space key immediately when box is started back up
* Select (don't click) Kali/GNU Linux, and hit letter e
* Go. to the ```Linux    /boot/vmlinuz...quiet splash``` line
  * At the end of that line, after splash, type ```single init=/bin/bash````
- single = single user mode
- init=/bin/bash = tells system to start up using /bin/bash
* Then hit ```control x```
* You will see a light blue screen and then a black screen with a root prompt
* Type the following lines of code
//this mounts as read and write and then changes the password
```
mount -rw -o remount /
passwd
df -h
sync
umount /
```