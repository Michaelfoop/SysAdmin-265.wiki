## Lab Summary

## Firewall Workstation
I started with setting up the firewall workstation. In the workstation settings, I added another network adapter so the first one went to WAN and the second one went to LAN. In the firewall, I configured both LAN and WAN interfaces and made sure connectivity was up by pinging google.com


## Windows Workstation
After setting the network adapter to the LAN, I added a new local administrator account called *michael.mehl.adm*. After, I went into the network settings and configured the IP address, Gateway, and DNS server, and then I changed the hostname of the workstation to *wks01-michael*

After that, I looked up 10.0.5.2 on google (the IP address of my Firewall), and did all the pfsense configuration. This set my workstation up to the internet and I was able to browse any website normally


## AD workstation

After setting the network adapter to the LAN, I ran the command *sconfig* to bring up the network settings, and then configured all of them and changed the hostname to *ad01-michael*

Next,  i used *powershell* to open powershell on AD workstation adn installed AD Domain services and also ADDS forest, under the domain name *michael.local*


## Management Workstation

After setting the network adapter to the LAN, I configured the network settings again and changed the hostname to *mgmt01-michael*. After the restart, I signed into **MICHAEL\administrator** account and opened Server manager and installed *AD DS and AD LDS Tools*, *DHCP Server Tools*, *DNS Server Tools*, and *File Service Tools*. 

Next, I opened **Active Directory Users and Computers** and added two new accounts, a domain named user and a domain named admin. Then, I opened the DNS manager for AD01 and made all the reverse lookup zones for the already created forward lookup zones (FW01, AD01, MGMt01, WKS01)

After, I went back and joined WKS01 workstation to the *michael.local* domain

****

## Commands

|Commands||
|-|-|
|sconfig|opens the network settings in AD01 workstation|