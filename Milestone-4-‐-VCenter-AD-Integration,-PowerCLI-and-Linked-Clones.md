# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

## Steps from the process
**Walkthrough the process of the lab**

## **Lab Outline: Setting Up Active Directory and Cloning VMs**

### **Milestone 4.1: Active Directory LDAPs SSO Provider**

1. **Set up AD Certificate Authority via PowerShell**
    - Requires DC1 reboot.
    - `Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools`
    - `Install-AdcsCertificationAuthority -CAType EnterpriseRootCA`

2. **Ensure You Have an “-adm” Account in AD**
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/8ca3cc65-5394-4178-8e9a-c4eac2ffb43a)

3. **Create “accounts” OU Structure**
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/ccbf544f-1622-4fae-90a5-25c4f714b850)

4. **Create vcenterldap Service Account**
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/452b21ea-f8e6-44dd-915c-78adf8294b48)

5. **Create vcenter-admin AD Group (Add Your -adm User)**
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/505a1a2d-f011-41cb-93ae-90b0d96602f7)

6. **Join vCenter to the Domain**
    - Reboot vCenter appliance (note: this is not just a power on/off of the VM!).
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/1b27adb5-99ad-4f75-89e7-77008e7afaba)

7. **Copy AD Cert to xubuntu-wan**
    - May require DC1 reboot.
    - `openssl s_client -connect davidad.david.local:636`
8. **Add New SSO Provider on vCenter (Active Directory over LDAP)**
    - Need the proper “DNs” for users and groups OU’s in AD.

9. **Add Your vcenter-admin Account to SSO Users and Groups - Administrators in vCenter**
> ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/bced8411-b305-40b0-9995-58f660073741)

### **Milestone 4.2: Powershell, PowerCLI, and Our First Clone**

#### LINKS: 
>> [Devin Video](https://drive.google.com/file/d/1liFbFGyNPJQTLrEnuhfQrf_aDJTpmwCa/view?usp=sharing)
>> [Devin Git](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies)
>> []()
>> []()
>> []()


1. **Install Ansible and PS dependencies**
    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/9b6a2448-bc18-4427-b34c-d395e15c6f52)

2. **Use PowerCLI to Clone DC1 and Create a Server2019 Base VM**
    **Create all the variables:**
    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/968c233a-a790-48b8-86d0-f4ad7e4b0a25)

3. **Clone Xubuntu and Pfsense as well**
    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/fddf5825-5037-441f-a55a-d48fa899fc7b)

    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/4f1bcc69-8390-4044-8b58-3ffcebabc8a7)
    
    > Files linked [HERE](https://github.com/dthomsen116/SYS-480/tree/main/Scripts)



### **Milestone 4.3: Ubuntu Server Base VM and Linked Clone**

1. **Create an Ubuntu 22.04.1 VM**
    
    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b5a0e74f-bfe5-405a-81b0-05ce3b3991aa)
    
    > Sysprep is found [HERE](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/)

2. **Use PowerCLI to Make an Ubuntu Linked Clone**
    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/8390dea4-7dda-492b-ab1c-cb634783ff59)

    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/8c2b5a63-3545-4bb1-a20a-b2678f3167ce)

    > ![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b2e236bd-a727-4044-9372-aa0fe293d1d9)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A