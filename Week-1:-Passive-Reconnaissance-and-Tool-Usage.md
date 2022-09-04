# Passive Reconnaissance
* Passive reconnaissance is the process of acquiring information about a target without actively engaging the target. It is the collection of data about your target using publicly available resources, also known as OSINT (open source intelligence)
* Things to look for while passively reconning
    * Company subdomains
    * Websites
    * Public IP addresses (including the one on the cloud AWS/Azure)
    * Leaked internal IP addresses
    * Public DNS records (MX mail records, etc.)
    * Leaked credentials (mainly on GitHub or Pastebin)
    * Previous breaches
    * Significant business change (e.g., acquisitions)
    * Business financial information (this can reveal a secret partner)
    * Business phone numbers (for social engineering)
    * Employee public information (for social engineering)
    * A company presence on social media (e.g., LinkedIn)
* Public Search Engines: There are various public search engines that have different features that will allow you to find out different information about your target
    * Google search engine: [google.com](http://google.com/)
    * Shodan online scanner: [shodan.io](http://shodan.io/)
    * DuckDuckGo search engine: [duckduckgo.com](http://duckduckgo.com/)
* Shodan: Shodan is a tool that scans the internet for you "Shodan is a search engine that lets users search for various types of servers connected to the internet using a variety of filters." https://en.wikipedia.org/wiki/Shodan_(website)
* Google Queries: Google is a very powerful search engine if you know how to use it properly, you can use it to find things like leaked credentials. Google has an advanced filter that allows you to perform complex searches on its database
* Information Gathering Using Kali Linux: There are many tools on Kali Linux that can be used for passive reconnaissance, some are free and some require a subscription, some of these tools are Dmitry and Maltego
* Whois Database: Every entity who buys a domain name is required to enter its personal information prior to the registration process. Most of this information will be published publicly in the Whois database. Domain providers allow you to secure this information for a fee, but there is a weakness, you can use the Whois command on your Kali Linux. The command will give you the following information:
* ```whois [domain]```
    * Registrant name
    * Contact phone number
    * E‐mail address
    * Entity physical address
    * Domain expiry date
    * NS (Name Servers) servers
* TheHarvester: This tool allows you to figure out the email format of the email addresses of a company (ex firstName.lastName@domain.tld)
* DMitry: DMitry (aka “deepmagic information gathering tool) is another application that does multiple things at the same time, it...
    * ‐w : Perform a Whois lookup.
    * ‐n : Retrieve records from [Netcraft.com](http://netcraft.com/) about the target.
    * ‐s : Look for subdomains.
    * ‐e : Search for e‐mail addresses.
    * ‐p : Scan for TCP open port (this is not passive).
* Maltego: Maltego is a great tool that contains everything you need to get the job done
* Transform Hub: Transform Hub is a collection of sites where Maltego will go to fetch the data (e.g., Shodan, Kaspersky, Virus Total, etc.).