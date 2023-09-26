This makes you learn how to disable root login via SSH. To do that you will first open /etc/ssh/sshd_config, and look for PermitRootLogin it will be commented usually so uncomment it and change the value from yes to no

PermitRootLogin no

You can test that by trying to log in as root.
Check the PAM auth log files for more info 
/var/log/secure: