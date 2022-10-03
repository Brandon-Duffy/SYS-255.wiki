Starting from the ground up.

**URLs for VMs**
https://viewportal.champlain.edu/
https://vcenter01.cyber.local/


***

**IPs**
WAN IP for me: 10.0.17.109
WAN is 10.0.17.0/24
Upstream Gateway is 10.0.17.2/24
![image](https://user-images.githubusercontent.com/97912287/193667772-93c51a18-efd9-4980-a619-36f69a06086e.png)

Edit settings of fw01 with the first network adapter assigned to WAN and second assigned to LAN-brandon network.
Open the fw01 VM and open command prompt. 
WAN or LAN will either be missing network config info or contain default IP addresses. 

**Assign Interfaces**
The interfaces should be assigned in the same order as in VMware configuration. WAN will be first, LAN second.
Check MAC addresses of fw01 interfaces in the VM settings on vsphere making sure they are correct for both the VM and fw01 cmd prompt. 

Once the cmd shows up, select "1" to edit interfaces,
em0 will be the wAN inferface MAC
em1 will be the LAN interface MAC
If prompted with optional interface, just hit enter.
A page will show up if they are assigned correctly. 

**Set interface IP addresses**

Select "1" again to pick the WAN interface, do not use DHCP for WAN IPv4 address, use /24 bit subnet mask.
WAN upstream gateway set to 10.0.17.2, use this for IPv4 name server as well. Respone no to DHCP
Press enter to bypass IPv6 config
When asked about HTTP for GUI, respond no as we want to use secure https

Select "2" again to configure the other Interfaces IP address

Select 2 to pick the LAN interface
We are not using DHCP
LAN IP address is 10.0.5.2 using 24 subnet
No upstream LAN gateway, we are that gateway, press enter.
No DHCP
Enter again to bypass IPv6 config
Do not enable LAN DHCP server, do not revert to HTTP


**Windows 10 - wks01**

Edit settings for wks01 that the network adapter is set to LAN
Hostname/computer name change to "wks01-brandon"
Go to PC properties and hit Change Settings, click "change" to rename the computer. 

W10 desktop will display champuser as the username, need to now set up a new local administrator account. 

**Set up of new Admin account**





