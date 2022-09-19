Use the “nmtui” command to bring up a window that allows you to edit the connection info such as profile name, IPv4 configuration, etc. when inputting the address, there is no subnet box so you have to put in /24 for our subnet. It allows you to enter the gateway, dns, and domain.

To restart the network, the command is "systemctl restart network"

To add a privileged user, simply do "useradd (name)", "passwd (username)" to set a password, then admin priviledge is "usermod -aG wheel (name)"
Wheel is the administrator group on CentOS

Once adding in our addresses into the "nmtui" we should be able to ping our fw01, ad01, and wks01, which worked. 

Adding A and PTR records is done on the our workstation VM with the DNS manager. Creating an A record will later show the option to also create a PTR record. 

Use "mkdir" in PowerShell to create a directory. 

The "man" command is used to display the user manual of any command that we can run on the terminal. 


Three useful commands:

More about the "cd" command - To go to the home folder, just use "cd", to move a level up do "cd (d)", to return to a previous directory "cd -"

"cp" command used to copy files and folders. Example: "cp brandon.txt brandoncopy.txt"

"rm" command to remove files. For a regular file deletion: "rm brandon.txt". For an empty directory deletion: "rm -r dirbrandon/". With files inside a directory to be deleted, add "f" after "-r" ie. "-rf"