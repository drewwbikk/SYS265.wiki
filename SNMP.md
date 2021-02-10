## Enabling SNMP Services on pfSense

Log into the administration portal, and under the "Services" dropdown, click "SNMP".

Then, check the box to "Enable the SNMP Daemon and its controls" at the top, and fill out the Settings. 
* Leave the port as default (161), and create a Read Community String to serve as a password.

Make sure to select the desired interface.

Restart the SNMP service at the top of the SNMP service menu. 

## Install SNMP Client on CentOS

`sudo yum install net-snmp-utils`

## Get SNMP Results

`snmpwalk -Os -c <community string> -v2c <system to get results from> system`
ex: `snmpwalk -Os -c SYS265 -v2c web01-andrew system`

## Install SNMP Server on CentOS

`sudo yum install net-snmp-utils net-snmp`

The `/etc/snmp/snmpd.conf` file will need to be changed to:
```
com2sec myNetwork <network address/netmask> <community string>
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```
ex: 
```
com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```
Start and enable the snmpd service.
```
sudo systemctl start snmpd
sudo systemctl enable snmpd
```
Add port 161/udp or snmp service to the firewall
```
firewall-cmd --add-service=snmp --permanent
firewall-cmd --reload
```