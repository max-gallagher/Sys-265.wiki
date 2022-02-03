**Before the lab started**

Before I started the lab I had to set up my web01 VM, this was done with nmtui as usual with the IP 10.0.5.200/24 and then add it to the DNS Records.


**Configure SNMP**

1.Open pfsense

2.Open the services drop down and click pfsense

3.Check the enable box, fill in name, location, contact, community (make sure to remember this), and set to LAN

**Configure nmon01**

Using nmtui set IP to 10.5.0.11/24, set DNS, domain, hostname, and a sudo named user. Add DNS records on server

**Install and test SNMP**

1.while on nmon01 run `yum install net-snmp-utils`

2.test it by using snmpwalk on your firewall  `snmpwalk -Os -c SYS265 -v2c fw01-max system`

**Install and setup SNMPD on web01**

1.SSH into web01 from mgmt01 and run `yum install net-snmp-utils net-snmp`

2. make a backup of the /etc/snmp/snmpd.conf file (I did this by writing it on to a file named snmpd.conf~

3.Now clear the old file and write these 4 lines of code

`com2sec myNetwork 10.0.5.0/24 SYS265`

`group myROGroup v2c myNetwork`

`view all included .1 80`

`access myROGroup "" any noauth exact all none none`

4. now enable and start the snmpd service `systemctl start` & `systemstl enable`

5. allow port 161/udp `firewall-cmd --permanent --add-port=161/udp`

**Install SNMP Service on AD01 & Install SNMP Tool on MGMT01**

-Open the server manager on mgmt01 go to add roles and features, go to features and install SNMP Service

-Also in the server manager go to add roles and features, go to features, click the remote administration drop down and then install SNMP-Tools

**Enable remote management of AD01**

1.Connect to AD01 in powershell by right clicking it in the server manager and clicking Windows Powershell

2.Run the command `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`

**SNMP Service Security AD01**

1. remote manage ad01 through the server manager 

2. click services then SNMP Service

3. add your community to the communities list (SYS265 in this case)

4.only accept SNMP packets from nmon01