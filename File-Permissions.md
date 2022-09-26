** How to create groups, add group members and adjust the rwx directory and file permission for user, groups and other **


Group Creation - "groupadd (name of group)"

Add a user to a group - "usermod -aG (group) (user)"

the "ls -l" command displays the current directory contents.

Changing a file owner - chown (user) (file)
Change the group associated with a file - chown (group) (user)

The identity and position of the "rwx" for permissions is like: first 3 are user, middle 3 are group, last 3 are others

To remove permissions of a group, it would look like "chmod g-(rwx) /marketing/. others would be "chmod 0-()" and to add in place of (-) it would be (+)

