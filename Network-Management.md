This week, on top of configuring DHCP, I enabled SNMP (Simple Network Management Protocol) on NMON01, which is then remotely accessed through MGMT01. This was done by enabling SNMP access on the pfSense firewall via logging in on WKS01. Nothing crazy about that.

Then  I had to install the SNMP client on NMON01 which was just a yum install and then checking if it could access the A records in the DNS. I checked my firewall to see if it would work:
![Checking if SNMP is live on NMON01](https://user-images.githubusercontent.com/70776282/107713318-fa979900-6c98-11eb-9d6d-a0e1662b281f.png)

After that was up and running, I needed to install the SNMP server (SNMPD) on WEB01 so that it would run constantly. This was done by setting a firewall rule to leave open SNMP's default port permanently so that UDP packets could freely access the network, thus enabling a connection:

![SNMPD running on WEB01](https://user-images.githubusercontent.com/70776282/107713442-40ecf800-6c99-11eb-8783-542e5dffc8de.png)

Once established, I needed to install SNMP management tools on AD01 and MGMT01, and remote management tools on MGMT01, so that I could run SNMP from an powershell ssh connection on MGMT01. 

I then did a few tests just to see how vulnerable the data is and honestly, it's kinda freaky how much is passed over the network unencrypted. Using tcpdump, you can easily snag the connection and interpret the packets on a connection from NMON01 to WEB01.