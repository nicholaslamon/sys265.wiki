This week I configured the DHCP on AD01 through MGMT01. This process was done by using the "Manage Roles and Features" option in Windows Server Manager and selecting AD01 and then installing DHCP. Once DHCP is install, I enabled a admin user for it, which was my domain admin account, and then configured it all within Windows Server Manager.
![Loading DHCP on AD01](https://user-images.githubusercontent.com/70776282/107706149-dd110200-6c8d-11eb-8175-0ba622fc39a3.png)

I set up a scope, defined the router to use, and the dns server to query. 
![Configuring the Scope for DHCP on AD01](https://user-images.githubusercontent.com/70776282/107706212-f1ed9580-6c8d-11eb-86d6-3c5876df0960.png)

Thats about it, DHCP ain't hard to set up. Here's my WKS01 box resolving an address from DHCP:
![DHCP resolving an address of WKS01](https://user-images.githubusercontent.com/70776282/107706266-0893ec80-6c8e-11eb-972c-1e46ab4cc490.png)
