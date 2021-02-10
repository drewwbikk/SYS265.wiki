# DHCP on Windows Server

## Install the DHCP Role and Remote Management Feature

To install DHCP on the remote Windows Server, click "Manage" -> "Add Roles and Features"

Select the remote server (ad01-andrew).

Select "DHCP Server"

Finish the installation and authorize DHCP on the local domain using a Domain Administrator's account.

Then, to install DHCP remote management, click "Manage" -> "Add Roles and Features"

Select the management server (mgmt01-andrew).

Select "Remote Management Tools" -> "DHCP"

Finish the installation.

## Configuring the DHCP Server

In Server Manager, click "Tools" -> "DHCP"

Right Click "DHCP" -> "Add Server"

Select the authorized DHCP Server and finish.

On the DHCP server, right-click "IPv4" -> "New Scope"

Name the Scope and click "Next".

Enter the desired IP Address Range, Length, and Subnet Mask and click "Next".

Enter any IP address or IP ranges you want to exclude from the pool and click "Next".

Enter the desired Lease Duration and click "Next".

Click "Next" to configure the above options.

Enter the default gateway that should be used and click "Next".

Enter the DNS server if it is not automatically configured and click "Next".

Click "Next" to skip WINS Server configuration.

Activate the Scope and click "Next".

Click "Finish".

**Clients on the network will now use this DHCP server to obtain IP addresses.** 