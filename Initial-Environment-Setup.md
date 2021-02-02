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

A _distributed system_ is a system whose components are located on different networked computers, which communicate and coordinate their actions by passing messages to one another from any system.
* Source: [Distributed Computing](https://en.wikipedia.org/wiki/Distributed_computin)

There are two general ways that distributed systems function: 
1. Each node works toward performing a common task and the end-user views results as one cohesive unit. 
2. Each node has its own end-user and the nodes share resources or communication services.

There are many benefits of implementing distributed systems.
* **Horizontal Scalability**-Since each individual node is generally independent of another, it is easy and inexpensive to add more nodes.
* **Reliability**-Distributed systems often are redundant. They can be made up of hundreds or thousands of nodes that are working together, and a single node failure generally does not cause interruptions of service. 
* **Performance**-Workload can be split between nodes on a distributed system, so they can be very efficient for paralleled tasks.

There are also some challenges of distributed systems.
* **Scheduling**-Distributed systems can sometimes have underutilized hardware when schedulers for tasks reach their limits. 
* **Latency**-The wider a system is distributed, the more latency there will be with communications.
* **Observability**-Gathering and monitoring hardware usage metrics for large distributed systems can be a significant challenge.

Distributed systems generally fall into one of four basic models:
1. **Client-server**-Clients contact the server for data, then format it and display it to the end-user.
2. **Three-tier**-Information about the client is stored in a middle tier rather than on the client to simplify application deployment (this is common for web applications).
3. **_n_-tier**-Used when an application or server needs to forward requests to additional enterprise services on the network.
4. **Peer-to-peer**-There are no additional machines used to provide services or manage resources. Responsibilities are uniformly distributed between peers, which can serve as either the client or the server.

* Source: [What is a Distributed System](https://blog.stackpath.com/distributed-system/)

### Containerization

_Containerization_ involves encapsulating or packaging software/code and all of its dependencies so it can run consistently on any infrastructure.

Containerization allows developers to deploy applications faster. Code is traditionally developed in a specific computing environment, and when transferred to a new location, there are often bugs and errors. Containerization can eliminate this problem by bundling application code with its dependencies like configuration files and libraries required for it to run. This package of software is then abstracted away from the host operating system, making it portable. 

* Source: [Containerization](https://www.ibm.com/cloud/learn/containerization)

### DevOps Process Flow

The DevOps process flow revolves around agility and automation. Each phase focuses on closing the loop between development and operations. Below is a visualization of this process flow.
![image](https://user-images.githubusercontent.com/70914096/106542452-df2ad200-64d1-11eb-8215-39d9741523b4.png)

#### Continuous Development

This is an umbrella term that describes the development process for clients. It involves continuous integration, continuous testing, continuous delivery, and continuous deployment. 

#### Continuous Integration (CI)

This is a software development practice where developers regularly merge their code changes into a shared repository where those changes are automatically tested. This ensures that the most up-to-date and validated code is always readily available. It also helps by allowing multiple developers to work on the same source code rather than waiting to integrate separate sections of code before release.

#### Continuous Testing

This is a verification process that allows developers to ensure that code actually works the way it was intended to in a live environment. 

#### Continuous Delivery (CD)

CD is the next step after CI. Changes are automatically built, tested, and packaged for release, so changes can be released at the click of a button.

#### Continuous Deployment

Continuous Deployment is the fully-automated version of Continuous Delivery (CD). With continuous deployment, all validated changes are automatically released to users. This eliminates the need for scheduled releases and can accelerate the feedback loop. In order for this to work well, organizations need to have a rigorous and reliable automated testing environment. Until then, CI and CD are recommended.

* Source: [DevOps Process Flow](https://www.lucidchart.com/blog/devops-process-flow)