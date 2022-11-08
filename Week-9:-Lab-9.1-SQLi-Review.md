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
Remove anonymous users? 
Disallow root login remotely? [Y/n] y[Y/n] y
Remove test database and access to it? [Y/n] y
Reload privilege tables now? [Y/n] y
```
* clone the sqli-labs-php git repository
```
mkdir -p ~/week9
cd ~/week9
git clone https://github.com/skyblueee/sqli-labs-php7.git
cd sqli-labs-php7
```
* edit sql-connections/db-creds.inc
