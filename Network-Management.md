This week, on top of configuring DHCP, I enabled SNMP (Simple Network Management Protocol) on NMON01, which is then remotely accessed through MGMT01. This was done by enabling SNMP access on the pfSense firewall via logging in on WKS01. Nothing crazy about that.

Then  I had to install the SNMP client on NMON01 which was just a yum install and then checking if it could access the A records in the DNS. I checked my firewall to see if it would work:
![Checking if SNMP is live on NMON01](https://user-images.githubusercontent.com/70776282/107713318-fa979900-6c98-11eb-9d6d-a0e1662b281f.png)

After that was up and running, I needed to install the SNMP server (SNMPD) on WEB01 so that it would run constantly. This was done by setting a firewall rule to leave open SNMP's default port permanently so that UDP packets could freely access the network, thus enabling a connection:
