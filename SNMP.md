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

## Install SNMP on Windows Server

Add the SNMP Feature on the desired windows server.

If you have a management server, add the SNMP remote management feature to the management server.

Use Computer Management to configure SNMP. 

You may need to add Remote Computer Management to Firewall.

If so, open a PowerShell session on the remote server, and use the following command:
```powershell
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```

In Computer Manager, Navigate to Services and Applications, Services, and then edit the properties of SNMP Service. 

Add your community string to accepted communities, and add the server you installed snmp server onto under Accept SNMP packets. 

## Capturing SNMP Packets

You can capture SNMP packets using tcpdump. It will display the community string in plaintext. 
```
sudo tcpdump -i ens192 port 161 -c10 -AAA
```
This will listen for SNMP packets on that machine. 

# Interesting Terms/Topics

## Community String

A community string is like a user ID or password that allows access to a device's statistics. When sending an SNMP request, the community string will be sent along with it, and if the string is correct, the device will respond with the requested information. 

Community strings are public! They should not be considered a security feature, and they are sent over the network via plain text.

SNMP v1 and v2 use Community strings, where SNMPv3 uses username/password authentication, along with an encryption key. 

* Source: [What is an "SNMP Community String"](https://www.paessler.com/whatisansnmpcommunitystring)

## SNMP Traps

SNMP Traps are most frequently used as alert messages. For instance, a Trap might report when a device is overheating. Traps are used to inform an SNMP manager when a significant event occurs at the Agent level.

What makes Traps unique from other messages is that they are triggered instantaneously by an agent, rather than waiting for a status request from the SNMP manager. 

There are two different methods used to encode alarm data in SNMP Traps. 

* Granular Traps: These each have a unique Object Identifier (OID) number so that SNMP managers can distinguish them from one another. 

* Payloads: These are configured to contain information about the alerts as payloads. These types will generally all use the same OID. 

* Source: [SNMP Traps Explained](https://www.pcwdld.com/snmp-trap)

## Object Identifiers (OID)

An OID in SNMP is an address used to uniquely identify managed devices  and their statuses. For example, there is a specific OID for the temperature of system A in your network. It helps with organization on large enterprise networks.

An OID is a string of numbers, and it might look like this:

1.3.6.1.4.1.2682.1.4.4.1.1.99.1.1.6

The first part of the OID (1.3.6.1.4.1) will look the same for every device. Following that, the next section is the device manufacturer. The following sections are all different organization types from the manufacturer.

* Source: [SNMP OID: Introduction for Industry Professionals](https://www.dpstele.com/snmp/what-does-oid-network-elements.php)