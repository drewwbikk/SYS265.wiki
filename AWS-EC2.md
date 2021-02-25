## Create a new EC2 Instance on AWS

On the EC2 Dashboard, navigate to Instances and Launch Instances.

![image](https://user-images.githubusercontent.com/70914096/109095153-31ce6700-76e9-11eb-92d3-16ae178c06c5.png)

Select the Amazon Machine Image (AMI) named "Red Hat Enterprise Linux 8 (HVM)"

Select the t2.micro instance type for a free-tier eligible option. Otherwise, select the instance type that fits the server’s needs best.

![image](https://user-images.githubusercontent.com/70914096/109095176-3e52bf80-76e9-11eb-8287-5a7ac2c95f83.png)

After selecting the instance type, Review & Launch the instance.

![image](https://user-images.githubusercontent.com/70914096/109095460-c5079c80-76e9-11eb-863e-f7807a50e5b2.png)

**A key pair will need to be created.** A prompt will appear to create a key pair. Name the key pair and download the private key. 

The instance will then be created and will appear under the Instances section of the EC2 Dashboard

![image](https://user-images.githubusercontent.com/70914096/109095234-575b7080-76e9-11eb-8580-98d52ba15d18.png)

## Open Inbound Ports to Allow Traffic

On the EC2 Dashboard, navigate to Security Groups and Create security group.

![image](https://user-images.githubusercontent.com/70914096/109095284-6b06d700-76e9-11eb-9f2b-ec4cc9daf2e0.png)

Add a new inbound rule. For this, there are multiple default inbound rules to select, or you can create a custom inbound rule. The below screenshot shows the addition of HTTP and SSH inbound rules.

![image](https://user-images.githubusercontent.com/70914096/109095315-7528d580-76e9-11eb-92de-54de4c383ade.png)

Save, and navigate back to the Instances section of the EC2 Dashboard.

## Establishing a secure SSH connection

On the Instance Dashboard, select Connect and copy the example SSH Client command.

![image](https://user-images.githubusercontent.com/70914096/109095506-df417a80-76e9-11eb-8f86-726af72f561a.png)

Open a PowerShell window where the downloaded key is, and paste the copied command. Note that the user for SSH is "ec2-user".

![image](https://user-images.githubusercontent.com/70914096/109095381-9c7fa280-76e9-11eb-90bc-65707d1803f2.png)

After installing and configuring a web server, using services like Apache or Python, navigate to the public IP address or public DNS found on the Instance Dashboard, and be sure to use the port configured in the security group. 

## Reflection

Navigating AWS and EC2 was familiar for me. In my SYS-255 class, I did my final project on creating and managing a web server on EC2. Therefore, I already had experience in this environment. In my project, I used an Apache server. So, the most troubling part was installing Python3.8 and starting the web server. CentOS8 ships with Python3.6 out of the box, and I followed multiple guides to install Python3.8 before finding the correct way (`sudo yum install python38` works well). Installing Server 2019 was also quite easy for me, since it was very similar when creating the instance and configuring the security group. However, I did find it interesting how AWS handles giving the Administrator password. You have to wait at least four minutes after creating the instance to get the password, and you need to supply your private key to decrypt the password. However, this is clearly explained in the creation process of the instance. Overall, I enjoy using AWS EC2; it's an accessible way to create servers on cloud computing. 