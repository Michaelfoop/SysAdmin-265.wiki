## Lab Summary
****
## Lab Summary

In this lab, I learned how to configure SNMP services on fw01, web01, and ad01, and also configure network monitoring system called nmon01 to query the systems for SNMP properties

First, I set up web01 workstation and gave it its network configurations and hostname. Next, I figured out how to enable SNMP service on fw01 pfsense tab.

Next, I set up the new nmn01 workstation and then installed the SNMP client on it. I then ran the snmpwalk command to show some of the SNMP values from fw01 to test it

Next, I made a backup copy of the snmpd.conf file and rewrote the original one to have 4 lines, allowed port 161/udp on the firewall permanently, enabled and started the snmpd service, all in order to get the next deliverable

After all that, I installed SNMP service on ad01 and SNMP tools on mgmt01. I enabled remote management on ad01 and invoked a remote powershell session to ad01 through mgmt01. I then changed the firewall rules by enabling the group **Remote Event Log Management**

I then added the SYS265 community string to the SNMP service tab on Computer Management in ad01

After that, I completed all the deliverables
****
|Commands||
|-|-|
|snmpwalk|Used to retrieve information from SNMP-enabled devices|
