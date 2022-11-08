# Lab 9.1 SQLi Review

Note: Made week9 folder

## Preparation
* Mysqld configuration on Kali
```
sudo systemctl enable mysqld 
sudo systemctl start mysqld
sudo mysql_secure_installation
```
* Note, current root password for mysql is nothing so hit [Enter]
```
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
Remove anonymous users? [Y/n] y
Disallow root login remotely? [Y/n] y
Remove test database and access to it? [Y/n] y
Reload privilege tables now? [Y/n] y
```
* clone the sqli-labs-php git repository
```
mkdir -p ~/week9 (DID THIS AT START OF LAB, SKIP)
cd ~/week9 (DID THIS AT START OF LAB, SKIP)
git clone https://github.com/skyblueee/sqli-labs-php7.git
cd sqli-labs-php7
```
* edit sql-connections/db-creds.inc
```
sudo nano sql-connections/db-creds.inc
```
![image](https://user-images.githubusercontent.com/60114072/200608065-6e6533ba-9c21-41f9-a4d0-f6dcf1b9c33f.png)
* for $dbuser, change root to your username and add a password, ```^x,y```

## start the application
* access the application and click on the Setup/reset Database for labs link.
```
pwd
php -S 127.0.0.1:8090 -t .
```
* open a browser web page, enter ```127.0.0.1:8090``` in search bar
![image](https://user-images.githubusercontent.com/60114072/200610340-f3d55c24-1aec-4373-8e76-a8a71b22aa06.png)
* open a browser web page, enter ```127.0.0.1:8090/sql-connections/setup-db.php``` in search bar
![image](https://user-images.githubusercontent.com/60114072/200610683-8e1ba205-f43f-4301-8d8d-a185bc98a03f.png)
![image](https://user-images.githubusercontent.com/60114072/200611236-ab161bb8-2e88-4931-8d19-3dffc77a598f.png)
![image](https://user-images.githubusercontent.com/60114072/200611459-d303e12b-3cac-4ab3-9659-ca7b2b724298.png)

## Deliverables
Add increased error handling and a debug statement for the raw sql as shown below.  By default php8 will suppress many of the error messages.
```
in kali terminal
cd /week9/sqli-labs-php7/Less-1
sudo nano index.php
```
* Add the following lines:
<img width="845" alt="Deliverable 0" src="https://user-images.githubusercontent.com/60114072/200614630-c1178f80-35e6-46ef-bffd-bf95f6a97a4b.png">
