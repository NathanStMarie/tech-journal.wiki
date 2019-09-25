 This page is about Linux File Permissions.
***
* Linux permissions are simply laid out. A directory or file will have permissions, represented by rwx flags.
* For example, look at this: 

![](http://linuxcommand.org/images/file_permissions.png)

* So, the order of the flags goes: User, Group, Other.
* The user is the owner of the file.
* The group specifies all users in the group of the file (specified next to the user)
* Other specifies all others, or those who are not the owner nor in the group. 

* To create a group, make use of the `addgroup [group]` command, where [group] is the name of the group you wish to create.
* To add group members, make use of the `usermod -aG [group] [user]`, where [group] is the name of the group you wish to add [user] to. 

* To change permissions for a file or directory, make use of the `chmod` command. You can simply do something like `chmod u+rwx,g+rw,o-rwx [file / directory]`. This would add reading, writing, and execution permissions to the user, add reading and writing permissions for the group, and remove reading, writing, and execution permissions for others.

* The notation that's easiest to remember on the fly is the u,g,o notation, which is used above. The way this works is simple, since you specify the type of permissions to change (u meaning user), whether to add or remove (+/-), and which permissions (r = read, w = write, x = execute)

