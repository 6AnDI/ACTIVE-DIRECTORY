# ACTIVE-DIRECTORY
Step-by-step guide to deploying and configuring Active Directory Domain Services (AD DS), Group Policy, and user management on Windows Server.

## What's Included

• Domain Controller Setup: Installing and promoting a Windows Server to a Domain Controller (AD DS).
• Network Configuration: Setting up static IP addressing, DNS, and DHCP services.
• Directory Structure: Creating Organizational Units (OUs), security groups, and user accounts.
• Group Policy (GPO): Applying baseline security policies and administrative controls across domain-joined machines.

## Purpose

Built as a reference and home-lab blueprint for IT administrators, students, and cybersecurity learners practicing Windows enterprise administration

## STEPS IN CREATING ACTIVE DIRECTORY USING WINDOWS SERVER 2025
Requirements:
a)	VM Ware – Type 2 hypervisor where we will host our virtual machine
b)	Windows Server 2025 – where we will carry out domain and user controls
c)	Windows 10 PC – login as clients in our domain

## Installation
a)	VMware 
b)	Windows server installation
(images/Installing_windows.png) 
c)	Windows 10 installation

## Windows Server
1.	After installation make sure you login to the **Administrator** account
This ensures that we have access to administrative privileges. After login in you will be able to see the server’s manager dashboard

2.	Next, assign the server its own static IP,
To do that, we will have to access the control panel:
Press the **Windows key + R**, and type **ncpa.cpl** , in the dialog box.
Double click on the network Adapter, **Ethernet0**
Double click also on the **Internet Protocol Version 4 (TCP/IPV4) Properties** option and toggle on the **Use the following IP address** option and the **Use the following DNS server addresses**.
Input the following as our IP preferences: -
-	The static IP to be assigned is **192.172.202.5 /24**
-	Default Gateway **192.168.202.1**
-	Preferred DNS server **192.168.202.2**
-	Alternate DNS **8.8.8.8**
-	
  ![](images/Network_ IP _Assigning.png)
 	
 	![](images/Server_IP.png) 

You will notice that the adapters status is still down. This is because the Server cannot communicate with the Host machine network.

To ensure the Adapter changes state to up we will need to go to the VMware Network Settings.

On the top left tool bar of the Vmware Click on the **VM** tab Scroll down and find **Settings**.

![](images/VM_toolbar.png) 

Click on the **Network Adapter** setting and Toggle on **Custom** adapter setting choose **Vmnet0** as the default adapter.

![](images/Network_Adapter_Setting.png) 

Go back to the VMware Tool bar and Click on the **Edit** tab

![](images/Edit_tab.png) 

Go to **Virtual Network Editor**, and ensure that the adapter Vmnet0 is on the same VLan network as our server which is **x.x.202.0.** If not, click on the **Change settings** button and change the IP address to **192.168.202.0 /24.**  Click on Apply and Exit

![](images/Virtual_network_editor_settings.png) 

Check on the adapter status in control panel and it should have the media state to Connected.
Adapter and network settings are very important as devices need to be on the same network as the server to be able to connect to where the domain is being hosted.

3.	After ensuring our Network setting is okay, we can now add our roles and features.
On the Dashboard, Click on **Manage** and Click on Add Roles and Features

You will see the wizard open up and we should be able to see **ADD New Forest** option, toggle it on and write the domain which in our case is **Automation.com**.

 Add password and ensure it follows the password requirements then confirm password
Click on **Next** till we get to the **Installation Page** then Click on **Install**.

## The server machine will restart and you will be required to login as the domain administrator.

4.	Our next step is to add Organizational units and Users.
On our Dashboard locate the Dashboard Tool bar and click on **Tools**, then Right click on **Active Directory Users and Computers**

![](images/Dashboard.png)

A box will appear where you will see the Domain we created earlier being listed
Go to the domain highlight and right click it
Then go to **New** then **Organizational Units**
A new window will appear and we will name it **HR**, do the same for IT and STOREs

![](images/Organizational_units.png) 

To add the **Users**,
Right click on the OUs created, go to **New**, then User.

![](images/Adding%20users.png) 

Add your details, password then save

![](images/User_details.png) 

**-After entering your Users, ensure they are listed on their respective OU’s.**




5.	Now we join our Windows 10 PC to the domain
We will configure our PC’s network First:

Press the **Windows key + R, and type ncpa.cpl** , in the dialog box.

Double click on the network Adapter, **Ethernet0**
Double click also on the **Internet Protocol Version 4 (TCP/IPV4) Properties** option and toggle on the Use the following IP address option and the Use the following DNS server addresses.
Input the following as our IP preferences: -
-	The static IP to be assigned is **192.172.202.6 /24**
-	Default Gateway **192.168.202.1**
-	Preferred DNS server **192.168.202.5**
-	Alternate DNS **8.8.8.8**

Then:
Go to settings and navigate to About PC

-	Always ensure you are logged in as the administrator
-	
Scroll down till you find blue links and specifically click on the **Advanced System Settings**
Under the **Computer name**, Click on the **change** button
Toggle on **domain** option which is under **Member of** and Enter the domain e.g. **Automation.com**
![](images/domain.png) 

**A dialog box will appear and require you to enter a username and password**

Enter the domain **Administrator username** and its **password** to be logged in. e.g. **Administrator**
After the credentials are okay and you’ve been welcomed to join the domain 
(images/Welcome.png) 
the computer will **restart** and then you will **switch user** 

![](images/switch_user.png) 

and **input** the User details which we created and it should be able to log you in

![](images/User_login.png) 

 






