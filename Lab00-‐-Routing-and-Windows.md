## Lab Summary

**Firewall Workstation**
I started with setting up the firewall workstation. In the workstation settings, I added another network adapter so the first one went to WAN and the second one went to LAN. In the firewall, I configured both LAN and WAN interfaces and made sure connectivity was up by pinging google.com

**Windows Workstation**
After setting the network adapter to the LAN, I added a new local administrator account called *michael.mehl.adm*. After, I went into the network settings and configured the IP address, Gateway, and DNS server, and then I changed the hostname of the workstation to *wks01-michael*

After that, I looked up 10.0.5.2 on google (the IP address of my Firewall), and did all the pfsense configuration. This set my workstation up to the internet and I was able to browse any website normally

**AD workstation**

After setting the network adapter to the LAN, I ran the command *sconfig* to bring up the network settings, and then configured all of them and changed the hostname to *ad01-michael*

Next,  i used *powershell* to open powershell on AD workstation adn installed AD Domain services and also ADDS forest, under the domain name *michael.local*

****

## Commands

|Commands||
|-|-|
|||