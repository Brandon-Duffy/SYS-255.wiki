Starting from the ground up.

**URLs for VMs**
https://viewportal.champlain.edu/
https://vcenter01.cyber.local/

https://www.pfsense.org/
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

Search "lusrmgr.msc" and open it. 
Add a new local user, remember these passwords. Change the account type.
Example below.
![image](https://user-images.githubusercontent.com/97912287/193671904-9e3d17c2-912c-430b-ad8f-7f1c2613f46d.png)

To add this new user to admin group, go to its properties, Member Of tab, and select admin group. "WKS01-BRANDON\Administrators"
Logout and Login again.

Once this is completed, we should now see that new information in a command prompt by using "whoami" , and "hostname" 

Edit Ethernet properties for IPv4:

Use the following IP addresses:
IP: 10.0.5.100
Subnet: 255.255.255.0
Default Gatewaty: 10.0.5.2

Preferred DNS server: 10.0.5.2


**W10 GUI config, connecting to internet**

We use pfSense here. Open a browser and go to 10.0.5.2, pfSense should pop up and login using the same PW as the PfSense console. 

**Wizard configuration**

Skip over the wozard and leave the setting checked to override the DNS server on PPP/WAN.
The General information will be:

hostname: fw01-brandon
Domain: brandon.local
Primary DNS: 8.8.8.8

Configure WAN interface:
RFC1918 Networks, uncheck "block private networks from entering via WAN"

System/user manager, set up a root password, but remember it. 12qw12qw!@QW!@QW

We should now be able to get a successful ping from fw01 to champlain.edu in Fw01 select 8 to get a shell, and ping it. "ping -c 1 champlain.edu"

On wks01 invoke powershell and get user information:
whoami
hostname
ping -n google.com
ipconfig /all

Then ensure it works by using Chrome navigate to champlain.edu 


***

**ADDS**

Edit VM properties on ad01 and set the network adapter as the LAN interface. Then start the VM and open Server Manager.

Change Ethernet adapter options for IPv4 properties again with the addresses of:
IP - 10.0.5.5
Subnet - 255.255.255.0
Gateway - 10.0.5.2 (make sure fw01 is running)
DNS - 10.0.5.2

If prompted to have PC discoverable, hit yes. Make sure time zone is correct. Reboot wks01 VM. 
