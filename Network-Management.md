This week, on top of configuring DHCP, I enabled SNMP (Simple Network Management Protocol) on NMON01, which is then remotely accessed through MGMT01. This was done by enabling SNMP access on the pfSense firewall via logging in on WKS01. Nothing crazy about that.

Then  I had to install the SNMP client on NMON01 which was just a yum install and then checking if it could access the A records in the DNS. I checked my firewall to see if it would work:
