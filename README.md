
<p align="center">
  <img src="https://img.icons8.com/color/96/active-directory.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>

This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used</h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Install Active Directory Domain Services
- Promote Server to Domain Controller
- Create a Domain Admin User
- Join a PC to the Domain and Configure Remote Desktop for Non-Admin Users
- Run PowerShell Script to Create Additional Users

<h2>Deployment and Configuration Steps</h2>

<p>
<img src="./images/ad-ds-installation.webp" height="80%" width="80%" alt="Active Directory Domain Services installation and domain controller promotion"/>
</p>

<p>
I first installed Active Directory Domain Services on my Windows Server VM. I then promoted the server to a domain controller, creating a new forest titled "mydomain.com". After the installation completed, the server restarted and I logged back in using a domain account.
</p>

<br />

<p>
<img src="./images/create-domain-admin.webp" height="80%" width="80%" alt="Creating a Domain Admin user in Active Directory Users and Computers"/>
</p>

<p>
Next, I opened Active Directory Users and Computers (ADUC) and created two Organizational Units (OUs), _EMPLOYEES and _ADMINS. I then created a new user named "Davin Daniels" within the _ADMINS OU, which would serve as my dedicated administrative account.
</p>

<br />

<p>
<img src="./images/domain-user-login.webp" height="80%" width="80%" alt="Successful login using the new domain user account"/>
</p>

<p>
After creating the administrative account, I logged out and signed back in using my new domain credentials. This verified that the domain user account was successfully created and could authenticate against the domain.
</p>

<br />

<p>
<img src="./images/powershell-user-creation.webp" height="80%" width="80%" alt="PowerShell script creating bulk Active Directory user accounts"/>
</p>

<p>
Lastly, I joined my Windows 10 VM, "Client 1", to my domain (mydomain.com), configuring its DNS settings to use the Domain Controller's private IP address. I also configured Remote Desktop to allow domain users to access the client machine. Finally, I ran a PowerShell script as an administrator to generate 10,000 user accounts in the _EMPLOYEES OU and verified that the accounts were successfully created in Active Directory Users and Computers.
</p>

<br />
