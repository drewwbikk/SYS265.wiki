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
Install-WindowsFeature AD-Domain-Services -IncludeManagementToold
```
* Install the Forest
```powershell
Install-ADDSForest -DomainName yourname.local
```

## Interesting Terms/Topics

### Distributed Systems

### Containerization

### Dev Ops / Agile Operations