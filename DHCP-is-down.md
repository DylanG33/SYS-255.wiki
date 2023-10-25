Step 1: In Server Manager, right click on FS01 --> Add Roles and Features --> Select DHCP Server. Leave everything like it is, and you should be good to go.

Step 2: In Server manager, right click on AD01 --> Add Roles and Features --> Go to the feature tab --> Role Administration Tools --> Select DHCP Server Tools

Step 3: n the Server Manager, you should be able to see a new section called DHCP, right click on FS01 and open DHCP Manager. Right click on IPv4 --> New Scope, then set the information below for it:

- Scope name: dhcp-dylan
- Start IP address: 10.0.5.150
- End IP address: 10.0.5.175
- Length: 24
- Select 'Yes' for Configure DHCP Options
- Router: 10.0.5.2