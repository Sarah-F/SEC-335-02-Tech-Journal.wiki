Note: Use vcenter02

# Assignment 1.2 - Kali VM

## Chrome Remote Desktop
* Open viewportal, from there open chrom and log into fake email set up for this class, also open up vcenter01
* Open Kali box
* log in
* Open terminal emulator (Icon in top lefthand corner)
* * Log in with champuser and change password using the ```passwd``` command
* Open chrome (click on Kali icon in top lefthand corner and type chrome in search bar)
* * Log in using email address for this class (ethhacksec335@gmail.com)
* * In search bar type ```remotedesktop.google.com/access```
* * * Install Chrome Remote Desktop
* * * Add app to chrome,
* * * Go back to link ```remotedesktop.google.com/access```
* * * Click set up remote access
* * * * Name: kali01-SEC335-sarah.fornaldes
* * * * Choose a pin: look at password manager
* Log out by clicking top most right-hand button
* Close vcenter
* In viewportal go to chrome and type ```remotedesktop.google.com``` in search bar
* * Click on your Kali box and log in
* * click ok on default
~~now you can copy paste

## Wireguard
* Open Kali box
* Go to terminal window
* * Install wireguard, enter the following lines of code
```
sudo apt install wireguard
sudo -i
cp /home/champuser/Desktop/wg0.conf /etc/wireguard
exit
sudo wg-quick up wg0
ip a
ping 10,0.5.22
nslookup 10.0.5.22
```


Deliverable 1:
Image of ip a command and chrome search of 10.0.5.21