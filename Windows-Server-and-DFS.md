## Windows Server Configuration

`sconfig` Enter System Configuration

Option 8: Network Settings

Set Static IP and DNS or DHCP

Option 1: Join Domain

Enter Domain name and Credentials, and then you are prompted to change the hostname before restarting.

Option 2: Change Hostname

On mgmt server: 

Manage -> Add Servers

Use the hostname and add server.

Add servers to DNS as well!

### In Case of Domain Join Issues

Sometimes an error may occur when joining the domain, and the server may end up in a state where it is joined, but unusable. In this case, log onto the local Administrator account, and use the following command:

Using an asterisk (*) in DPassword will tell the computer to prompt for the password. 

/Force will force removal even if the domain does not contain the matching Computer object. 

`netdom remove <hostname> /Domain:<domain.name> /DUser:<domain admin account name> /DPassword:* /Force`

Then, use `sconfig` to rejoin the domain as normal.

## DFS

Install the DFS Namespaces and DFS Replication roles on the mgmt server, and install File Server and DFS Replication on the DSF Servers. 

Then, you can create shares from the MGMT server and have multiple shares for DFS Replication.