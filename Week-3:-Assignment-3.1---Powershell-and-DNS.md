# Assignment 3.1 - Powershell and DNS
*💡We don't always have a Kali box handy when we are trying to get information on a target, we can also scan laterally using a system we have targeted and exploited.

* Open win10 box, open powershell
* Enter the following line in powershell
```Resolve-DnsName -DnsOnly 192.168.3.100 -Server 192.168.4.4 -ErrorAction Ignore```

Extend the one liner by creating a powershell script that takes a network prefix, the dns server to use (one of the cyber.local dns servers).

* open powershell ise
* click file, new, enter script in white part of screen
https://github.com/Sarah-F/SEC-335-02-Tech-Journal/blob/main/Week%203/Assignment%203.1%20-%20Powershell%20and%20DNS/dns-resolver.ps1
* Run the code in powershell---------------------------------
```.\dns-resolver.ps1 192,168,3 192.168.4.5```----------------------------------

* Deliverable 1.  Provide a screenshot similar to the one below showing the program run against the foster subnet.  The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.
```.\dns-resolver.ps1 192,168,3 192.168.4.5```

* Deliverable 2.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your powershell dns resolver.  Alternatively, you can provide a link to your one liner in your github documentation.
  * screenshot of github code to make dns-resolver.ps1