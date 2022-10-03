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
![image](https://user-images.githubusercontent.com/97912287/193676319-5e917463-faa1-42c6-8034-6e6d41cd9798.png)

Now check networking with powershell, check if hostname has been set and we have internet by pinging google. 

*Adding ADDS role**

Open Server Manager

On Manage tab, hit "Add roles and features", and check the box for "Active Directory Domain Services". Add features for ADDS
Once done, choose restart destination server option and select yes on the confirmation dialog. 

Once this is complete, we will configure the server to be the primary domain controller for our domain, which is brandon.local Select the link to Promote this server to a domain controller. 
Create a new forest under Deployment Configuration, set it as brandon.local
DSRM password - 12qw12qw!@QW!@QW

Reboot

When logging back in, login as the domain admin. 

We will see that our ad01 server network config has changed with the DNS as 127.0.0.1 and DNS quiries not handled locally are sent to fw01 wich will then forward it to its DNS server. 

**Adding a DNS record**

Open DNS manager from Server Manager/DNS/AD01

Open forward lookup zone, and add new host "A or AAAA"

Host will be - fw01-brandon
Fully qualified domain name - fw01-brandon.brandon.local
IP - 10.0.5.2
checkmark on PTR record. 

Create a reverse lookup zone:
Right click on Reverse Lookup Zones and add New Zone. 
The IP will be 10.0.5.0/24 - network ID will be 10.0.5

Create a new PTR record from the A record of fw01-brandon and ad01-brandon by unchecking, applying checking the update PTR record box, and reapplying fw01 properties. 

With this done,  reverse dns entry for fw01 and ad01 should now be in the 5.0.10 reverse lookuip zone. 
![image](https://user-images.githubusercontent.com/97912287/193678838-4d4bd0ae-de9a-4ab2-beef-4bf939b1734d.png)


**Create Named Domain Users on ad01**

On ad01 on Server Manager, AD DS, go to "Active Directory USers and Computers"

Right click on users folder and add new user. Name is brandon.duffy-adm. Logon name as brandon.duffy-adm, user logon name as BRANDON\ and setting the next tab as brandon.duffy-adm and then uncheck user must change password at next login. 

Add this user to the Domain Admins Group. Right click on the user and click  "Add to group" and in the box Type Domain Admins

Then create a non privileged account but skip the addition to domain admins and name it brandon.duffy without the -adm

**Preparing wks01 to join brandon.local**

In wks01 DNS under IPv4 properties again set it to 10.0.5.5 which is ad01s address. 

Open Powershell and verify these commands show correct info:
hostname
whoami
ping fw01-brandon
nslookup 10.0.5.2
nslookup fw01-brandon.brandon.local
ping fw01-brandon.brandon.local

Ping the domain itself with "ping brandon.local"

**Join wsk01 to new domain**

Control panel - system and security - system then properties. This is if we have not changed the hostname from the random assigned name, name is wks01-brandon

If all went well, we will be prompted for an admin password, use the one we just created on AD01. 
Restart wks01. 

Verify that wks01-brandon is added to domain, make sure those 2 new users show up, then login to the system using the new regular domain user account, not the admin account. Sign into your domain and not the local workstation. User: brandon.duffy@brandon

Ensure it is working by opening a powershell prompt on WKS01, and input these commands:
nslookup 10.0.5.2
nslookup fw01-brandon
nslookup brandon.local
whoami
hostname


***




