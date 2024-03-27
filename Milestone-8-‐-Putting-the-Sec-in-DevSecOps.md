# Thomsen Tech Journal

# Worked alongside:

### - [Max B.](https://github.com/Berrym-tech/)
### - [Jacob M.](https://github.com/Jacob-Mayotte)
### - [Miles C.](https://github.com/squatchulator)
### - [Miles C.](https://github.com/soup-hacker)

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

What is the goal of the assignment?

Use your 480-Utils Script to deploy the Linux Server of your choice. May need to do some post-deployment configuration (ubuntu or rocky playbook) to prep the system for ansible. Or can be included in one playbook.

Use Ansible to install the SIEM of your choice on the BLUE1-LAN, examples might include: Splunk, Graylog, Wazuh, an ELK Stack, Velociraptor, FleetDM. Note, if you are running low on resources, delete some of the rocky or linux systems created during the previous provisioning milestone. Your ansible script should install the software Use Ansible to install a SIEM agent of your choice on a BLUE-LAN based system (not the SIEM). Your goal is to install the server and agent and get the events flowing without manual intervention.

## Steps from the process
**Walkthrough the process of the lab**
- [Research Precursor](https://github.com/dthomsen116/SYS-480/wiki/Milestone-8-Precursor-%E2%80%90-SIEM-Research)

### Step One: Run the [SIEM Provisioning Playbook](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/siem-prov.yaml)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f722a8f5-0c5f-4966-93f3-8cae5703c276)

### Step Two: At the same time, Run the [Agent Provisioning Playbook](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/Ubu-conf.yaml)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/6862e51e-c6b0-43eb-ad9f-2bd97a1b1ea3)


### Step Three: Run the [Wazuh Installation Playbook](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/siem-conf.yaml)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/dba1d582-3b33-4454-8089-b8ff76e32f05)


### Step Four: Run the [Agent Creation Playbook](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/agent-conf.yaml) 

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/4882a73e-0ba0-41b7-8afd-030ba6bf5b52)


### Step Five: Login to Wazuh and check...

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/e3c6bc0a-41c7-4bfa-b3d1-6c798a96b28b)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/6033d328-1ee4-4dae-bb8f-aba791ec793b)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b7f25f41-43c3-4dfb-9699-857b3fdef177)





## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


### Troubleshooting Links

- [wazuh install guide w ansible 1](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/install-ansible.html)
- [wazuh github](https://github.com/wazuh/wazuh-ansible/tree/master/roles/wazuh/ansible-wazuh-manager)
- [wazuh install guide w ansible 2](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/index.html)
- [wazuh install guide](https://wazuh.com/install/)
- [Deployment on a single box](https://computingforgeeks.com/deploy-wazuh-on-linux-using-ansible/)
- [Output Display for Password](https://stackoverflow.com/questions/42302522/ansible-how-to-get-output-to-display)
- [Password Collection](https://www.reddit.com/r/Wazuh/comments/17owyt9/wazuh_user_and_password/)


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

So many...

### Ansible:
- Common syntax issues as well as commands often not being properly run 
> - This was mainly seen with firewall rules as well as starting/enabling the services.
- Creation/Managing of multiple playbooks/inventory files
- Hosts with DHCP addresses when rebooted would change IP and mess up agent configs or the main Wazuh Config

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/3c39fa8b-165e-4c03-a54f-79a1805390ca)
> Have to navigate to .ssh/known_hosts and just nuke everything in the file and the issue resolves. It gets caught up on an old host assignment due to constant cloning and editing of machines


### Hosts:
- Blue Network
> - Didnt have a DNS (that was being used to config most of the boxes) so I created a temporary AD that works as the 10.0.5.5 DNS to allow the Blue01 Network to reach the internet (using domain names)

- Centos
> - Old so its not ideal to interact with compared to the other OSs that were available.
> - Wazuh states that Centos is the ideal system for the SIEM environment. 
> - Changing the IP on Centos using Ansible is causing many headaches for several reasons. 
> > a) The SIEM was being installed on Centos so if a reboot is necessary for the playbook/services to function, the VM would receive a new DHCP lease and change the address, causing more config issues within later playbooks
> > b) Setting the static address on centos is done with file replacement, similar to VYOS. 
> > c) When attempting this, many errors and issues arose across ansible, as well as the host itself.
> To get around this I used Ubuntu (on accident but it worked) for the SIEM which seemed to be fine with a few minor tweaks


## Further Questions
**List out any questions that arose while working on the assignment.**

N/A