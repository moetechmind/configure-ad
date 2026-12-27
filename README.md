# Active Directory lab in Microsoft Azure

I set up a small Windows domain in Azure: one domain controller, one client computer, and a large batch of user accounts created with PowerShell.

I completed this lab as part of my IT training with CourseCareers.

## Lab setup

| Machine | Operating system | Role |
| --- | --- | --- |
| DC-1 | Windows Server 2022 | Domain controller and DNS server for `myadproject.com` |
| Client-1 | Windows 10 (21H2) | Computer joined to the domain |

Both virtual machines were in the same Azure resource group and virtual network. I connected to them with Remote Desktop.

## What I did

### 1. Prepared the network

- Created both virtual machines and gave DC-1 a static private IP address, so Client-1 could always find it.
- Ran a continuous ping from Client-1 to DC-1.
- Allowed inbound ICMPv4 in the Windows firewall on DC-1, then confirmed on Client-1 that the ping was getting replies.

### 2. Created the domain

- Installed Active Directory Domain Services on DC-1.
- Promoted DC-1 to a domain controller in a new forest, `myadproject.com`.

### 3. Set up an admin account

- Created two organizational units (OUs), `_EMPLOYEES` and `_ADMINS`.
- Created a user, `jane_admin`, and added it to the Domain Admins group.
- Used `jane_admin` for admin work from then on, instead of the original local account.

### 4. Joined the client to the domain

- Changed Client-1's DNS server to DC-1's private IP address in the Azure portal, then restarted Client-1. A computer has to use the domain's DNS to find the domain controller.
- Joined Client-1 to `myadproject.com`.
- Confirmed that Client-1 appeared in Active Directory Users and Computers, and moved it into a `_CLIENTS` OU.

### 5. Gave standard users remote access

- Allowed the Domain Users group to connect to Client-1 with Remote Desktop.

In a real company, Group Policy would be a better way to apply this setting to many computers at once.

### 6. Created users in bulk

- Ran a PowerShell script on DC-1 that generates random names and creates close to 1,000 accounts in the `_EMPLOYEES` OU.
- Signed in to Client-1 with one of the new accounts to confirm that it worked.

I didn't write the script. It comes from [Xinloiazn/configure-ad](https://github.com/Xinloiazn/configure-ad/blob/main/adscript.ps1). It gives every account the same password, which is only acceptable in a temporary lab.

### 7. Cleaned up

- Deleted the Azure resource group so the lab wouldn't keep adding charges.

## Skills practiced

- Installing Active Directory and promoting a domain controller
- Managing users, groups and OUs
- Joining a Windows computer to a domain
- Checking connectivity, DNS settings and firewall rules
- Running PowerShell scripts for account creation
