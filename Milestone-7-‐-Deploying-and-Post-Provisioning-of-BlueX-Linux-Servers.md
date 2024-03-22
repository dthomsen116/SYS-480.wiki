# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this module, we will be deploying 5 linux servers directly to a DHCP enabled BlueX LAN:
(3 Rocky Linux and 2 Ubuntu).  Network configuration on FW-Blue1 will be adusted similarly to the way we provision vyos.  We will then adjust the networking configuration on 5 linux hosts.


## Steps from the process
**Walkthrough the process of the lab**

### Install, Deploy, SysPrep A Rocky Base

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/762b0578-01d5-4de2-a7e2-91c818333729)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/11464201-e383-4034-a41e-1557a3d16230)

**Everybody say, "Thank you Devin for your Sys-prep Scripts!"**

[Rocky SysPrep Script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/ff1a707b-ac8e-49e1-ae32-62c0305af52e)

Snapshot!

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/0a98bc26-4c3d-4bef-983d-2594fbac7509)


### **2. DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw**

- Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface

- Add the Blue1 Gateway

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/cde07467-bb65-4e99-8a1a-1c41ff47b570)

- Add the Static Route

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/51bf484c-4809-4018-9419-cd546f790a61)


### - 3 Ansible!

[Blue-Conf Playbook](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/blue-conf.yaml)

1. Change the Inventory file to yaml for easier viewing

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/da1fcdda-e1c3-411c-9868-0d615f7b6741)

2. Create the DHCP Blue-Conf playbook

- Just has to run a list of commands that create a DCHP pool and networks the box

```yaml
 - name: configure Vyos DHCP
      vyos_config:
        save: yes
        lines:
          - set service dhcp-server global-parameters 'local-address  {{ lan_ip }};' 
          - set service dhcp-server shared-network-name {{dhcp_name}} authoritative
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} default-router {{lan_ip}}
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} name-server {{dhcp_name_server}}
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} domain-name {{dhcp_domain}}
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} lease 86400
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} range {{dhcp_name}}-pool start 10.0.5.100
          - set service dhcp-server shared-network-name {{dhcp_name}} subnet {{lan_network}} range {{dhcp_name}}-pool stop 10.0.5.150
```

Run it!

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/33785de4-d7cb-41ff-ac73-9ba7924a632a)

Create Rocky Images and Check IPs

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/a21616a2-0774-4f2c-b1dc-48ab97ba60ec)


![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f903b2fd-d203-4ec9-959d-6d03f5aacd2b)


## Ansible Script Descriptions

[Rocky-conf.yaml](https://github.com/dthomsen116/SYS-480/wiki/Milestone-7-Scripts-Description)

[Ubu-Conf.yaml](https://github.com/dthomsen116/SYS-480/wiki/Milestone-7-Ubuntu-Script)

Both of these scripts are very similar but with some slight changes mainly in the Ubu-Conf

 - Uses Netplan template seen below

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/224d086a-9782-42a2-a92f-e153a64562ca)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**
N/A. Went pretty smooth.

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

Other than basic troubleshooting between the networks and ansible script, there were no huge issues other than the task listed that I required Cole's help with. For some reason the way I was trying to manage the paths and the config files were not working due to a different method I used. 

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A