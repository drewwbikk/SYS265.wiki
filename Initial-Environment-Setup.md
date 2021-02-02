## Setup Notes

### Configure pfsense on fw01

Configuring pfsense starts on fw01's command line.
* Assign WAN & LAN ports
* Assign WAN & LAN IP addresses
   * Be sure to also assign WAN gateway IP address

Configuration can then move to the GUI-Based web interface.
* Default credentials are admin/pfsense
* Reset the admin password
* Set the system hostname
* Set primary DNS (8.8.8.8 is Google's DNS and a good choice)

### Configure ADDS on ad01

In this environment, ad01 is running Windows Server Core. This means that there is no GUI. While it may seem much more difficult without a GUI, PowerShell commands and command-lets are intuitive and it is easy to start configuring through PowerShell commands. 
* Configure Network Services using `sconfig` command
* Add ADDS (Active Directory Domain Services) role to ad01
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
* Install the Forest
```powershell
Install-ADDSForest -DomainName yourname.local
```

### Add Initial Users to Domain

You will want to add two users: `yourname` and `yourname-adm`. `yourname` will be the account you use normally on the domain, while `yourname-adm` will be the account that is a Domain Admin, and you will use that account's credentials when it is necessary to perform tasks that need administrator permissions. **Do not use your -adm account when you don't need to.** While staying logged on to your -adm account unnecessarily can be a security risk depending on how your environment is setup, the bigger risk is making accidental changes to the domain that either cannot be reversed, or will take an exorbitant amount of time to fix. The simple separation of your administrator privileges can help prevent issues like these.

* Create the User
```powershell
# Create the accounts
New-ADUser yourname
New-ADUser yourname-adm

# Set the passwords for the accounts
Set-ADAccountPassword -Identity yourname
Set-ADAccountPassword -Identity yourname-adm

# Enable the accounts (Note: You can only do this after setting the password)
Enable-ADAccount yourname
Enable-ADAccount yourname-adm

# Add the -adm account to the Domain Admins group
Add-ADGroupMember -Identity "Domain Admins" - Members yourname-adm
```

### Configure mgmt01

In this environment, mgmt01 is a Windows Server with a GUI that will be used to remotely manage the Server Core systems on the domain.

Using `sconfig`, configure the network settings and join mgmt01 to the domain.

Then, install Remote Server Administration Tools on mgmt01 for ADDS, DNS Server, DHCP Server, and File Services.

Add ad01 to the list of managed servers.

### Configure DNS

A forward lookup zone will automatically be created with DNS named the yourname.local. Be sure to create a Reverse Lookup Zone for the LAN network. 

## Interesting Terms/Topics

### Distributed Systems

### Containerization

### Dev Ops / Agile Operations