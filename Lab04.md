Important Commands to Remember:

You can now start the dhcp server using the following commands:

* sudo systemctl start dhcpd
* sudo systemctl enable dhcpd

You will also need to configure the firewall for CentOS, you can do that using the following commands:

* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload

