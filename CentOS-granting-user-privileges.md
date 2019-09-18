* In order to use the `sudo` command in CentOS 7, your user must be apart of the `wheel` group.
* To list your user's groups, use the `groups` command.
![CentOS groups command output screenshot](https://drive.google.com/file/d/1NZ1wSyN4VLq2w7qOIIwVTCkI1pagrn2Q/view?usp=sharing)
* To add a user to the `wheel` group, use the command: `usermod [user] -aG wheel`, where [user] is the user.