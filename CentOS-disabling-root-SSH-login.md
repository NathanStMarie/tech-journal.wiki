* To disable root SSH login on CentOS, modify the /etc/ssh/sshd_config file to have the following line:
* `PermitRootLogin no`
* Note: The line may already exist and say yes, modify it to be this line and remove any '#' before it, as to negate the comment. 
