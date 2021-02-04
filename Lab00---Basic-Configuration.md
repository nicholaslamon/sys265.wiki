This first lab was just the set up of my domain. Nothing crazy, just configuring an AD DS windows command line server, a Windows 2019 Server Manager box, a windows workstation and a pfSense Firewall. I started with the pfSense Firewall, changing its address to a static address that the other boxes will know, and then set up the Windows workstation, configuring it to access the firewall and pass information through it so we can access the internet. That was tested by pinging both champlain.edu and google.com. After the workstation had been configured, I set up ad01 and mgmt01, setting their addresses and creating a domain named "nicholas.local." After that, I added the Windows workstation to the domain, created 2 named users, nicholas lamon, which is just low access account, and nicholas lamon adm, a domain admin. Once that was done, I added ad01 to mgmt01 so that it could be managed with a gui, and then set up A and PTR records for all devices on the network.

In general, I liked last semesters class and so I'm excited to see how this class runs in terms of what we learn.

3 things I want to learn about are:

Powershell commandlets: I feel like sometimes it's assumed that we know how to use powershell and its millions of commands. However, I got stuck on 1 command in this weeks lab for 30 minutes and all I needed to change was a zone name. It's mildly infuriating.

Connecting Domains to one another: I feel like group work is going to be huge this semester, and so understanding how to bridge my domain to say, Nick Rubera's domain, would be important.

How to use git with Linux, but I feel like I'll learn more about that in another class so...