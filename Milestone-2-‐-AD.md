# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller. and vCenter.  Additionally, we will begin managing our Hypervisor from xubuntu-wan.

## Steps from the process
**Walkthrough the process of the lab**

### 1. Creating Sysprepped Windows Server 2019 Baseline:
#### a. Install Windows Server 2019 on ESXi
>- Pull ISO to ESXi datastore: \rackstation2\CYBER-SHARE\ISOs\SP24\480
>- Create a new VM with 4GB RAM, 90GB HDD, and Network adapter on VMNet
>- Choose Thin Provisioning and Desktop Experience
>- Enter Audit Mode using CTRL+SHIFT+F3
>- Open PowerShell and run 'sconfig'
>- Configure Windows updates, timezone, and install all updates
#### b. Install VMware tools
>- Right-click in host console, guest OS - install VMware tools
#### c. Download and customize Sysprep script
>- Use wget to download the script
>- Edit the script, uncomment lines for creating the deployer user
>- Unblock the file and change execution policy
#### d. Run Sysprep script
>- Reboot after script completion
>- Manually run sysprep command mentioned in the script
#### e. Snapshot and finalize
>- Shut down VM, remove CD/ISO, and take a snapshot named 'Base'

### 2. Configuring Active Directory (AD) Remotely:
#### a. Start the VM from the 'Base' snapshot
#### b. Add Administrative user password
#### c. Change network segment to 480-WAN, assign IP (10.0.17.4/24), and set hostname to dc1
#### d. Configure DNS and Gateway pointing to vyos:10.0.17.2
#### e. Rename the computer if not done during the initial setup
#### f. Use PowerShell/SSH from xubuntu-wan to complete the configuration
#### g. Document all commands in the tech journal

### 3. PowerShell Commands for AD Setup:
#### a. Install Active Directory Domain Services (ADDS)
#### b. Install DNS
#### c. Create A and PTR entries for:
>- vcenter.yourname.local at 10.0.17.3
>- 480-fw at 10.0.17.2
>- xubuntu-wan at 10.0.17.100
>- dc1 (PTR only) at 10.0.17.4
#### d. Enable Remote Desktop via PowerShell
#### e. Install DHCP services
>- Create a DHCP scope from 10.0.17.101-150
>- Router: 10.0.17.2, DNS server: 10.0.17.4
#### f. Create a named domain admin (yourname-adm.yourlastname.local)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

N/A Basic Sysprep of an AD

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A