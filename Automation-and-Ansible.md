## Installing Ansible

Create a `deployer` account with sudo privileges to use ansible with.

To install Ansible: `sudo apt install ansible sshpass python3-paramiko`

Use `ansible --version` to check that Ansible is installed.

## Preparing Hosts for Automation

To make life easier, create a password-protected RSA keypair that will allow passwordless ssh. 

`ssh-keygen -t rsa -C "<name>"` Ex: `ssh-keygen -t rsa -C "sys265"`

Then, use `ssh-copy-id` to copy the public key to the other hosts to allow SSH.

`ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<host>`

`ssh-agent` will allow you to decrypt your private key for a certain amount of time so that you only have to type the password every so often. In this example, it is 14400 seconds (4 hours). 

`eval $(ssh-agent)` This checks if ssh-agent is running, and runs it if not.

`ssh-add -t 14400`

Now, you can ssh into your remote machines temporarily without entering a password. 

### Linux

Configure networking and create a `deployer` account with sudo privileges. Note: the password for the `deployer` account must be the same on all machines.

### Windows

Configure networking and create a `deployer` account with Administrator privilegs. Note: the password for the `deployer` account must be the same on all machines.

Ensure the OpenSSH service is installed and running. If it is not installed, use the following Powershell commands to install it:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

If, when logging in over SSH into the Windows machine, you get a normal command prompt instead of Powershell, use the following commands in Powershell to change the ssh shell to powershell:

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

## Ansible Playbooks

Create the following directory structure:
```
~/ansible/
    ansible.cfg
    inventory.txt
    roles/
```

In [ansible.cfg](https://github.com/drewwbikk/SYS265/blob/main/ansible/ansible.cfg), set all configurations to default except `host_key_checking`, which will be `false`

```
[defaults]
host_key_checking = false
```

Add hosts and host types to [inventory.txt](https://github.com/drewwbikk/SYS265/blob/main/ansible/inventory.txt). Ex:

```
[apache]
ansible1-andrew
[webmin]
ansible2-andrew
[windows]
mgmt01-andrew
wks01-andrew
[windows:vars]
ansible_shell_type=powershell
```

This has host groups apache, webmin, and windows. windows:vars type specifies to use Powershell for commands.

### Webmin

To install webmin to the webmin host types using ansible, use the following command to get webmin:

`ansible-galaxy install semuadmin.webmin -p roles/`

Then, create the [webmin.yml](https://github.com/drewwbikk/SYS265/blob/main/ansible/roles/webmin.yml) playbook:

```
---
- name: webmin
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
  - semuadmin.webmin
  
  tasks:
  - name: add firewall rule
    firewalld:
      port:10000/tcp
      permanent: true
      state: enabled
```

The task at the bottom will deal with the role not properly dealing with CentOS 8 firewall.

Execute the playbook with `ansible-playbook -i inventory.txt roles/webmin.yml`

Then, once finished, webmin will be installed on the webmin host types and can be navigated to at `hostname:10000`.

### Apache

To install apache to the apache host types using ansible, use the following command to get apache:

`ansible-galaxy install geerlingguy.apache -p roles/`

Then, create the [apache.yml](https://github.com/drewwbikk/SYS265/blob/main/ansible/roles/apache.yml) playbook:

```
---
- name: apache
  hosts: apache
  become: true
  vars:
    apache_listen_port: 8080
  roles:
  - geerlingguy.apache
```

Execute the playbook with `ansible-playbook -i inventory.txt roles/apache.yml`

Then, once finished, apache will be installed on the apache host types and can be navigated to at `hostname:8080`.

### Chocolatey

Construct a new playbook within the roles directory called [windows_software.yml](https://github.com/drewwbikk/SYS265/blob/main/ansible/roles/windows_software.yml).  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

This playbook will use chocolatey to install windows applications Firefox, 7zip, and Notepad++.

```
---
- name: install windows applications
  win_chocolatey:
    name:
    - firefox
    - 7zip
    - notepadplusplus
    state: present
```

To run the playbook, use the following command structure:

`ansible-playbook -i inventory.txt roles/windows_software.yml -u <user[@domain]> --ask-pass`

Ex:

`ansible-playbook -i inventory.txt roles/windows_software.yml -u andrew.bikowicz@andrew.local --ask-pass`

Using chocolatey may take some time. Do not run the command over and over again. If it fails, wait a bit and try again. 