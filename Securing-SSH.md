How to disable SSH Root Login:

use nano to pull up the text editor for sshd_config

It will look like: $ nano /etc/ssh/sshd_config

In that file, find "#PermitRootLogin yes"

Then remove the "#" symbol and yes from the end: "PermitRootLogin no"

When trying to login with PuTTy into the root, it should say access denied. For me, when I attempted the "cat /var/log/secure | grep "not met" " command, nothing came up. 