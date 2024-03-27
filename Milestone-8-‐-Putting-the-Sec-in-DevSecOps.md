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

### Step One: (Unnecessary but explained why) Create an AD and MGMT for the Blue Network

- Clone base Windows Server for Blue01

- Ran into a DNS issue with Blue so the AD is necessary for DNS resolution at the 10.0.5.5 address

- MGMT box is not *necessary* but it confines all of the management of the Blue network to the network. This also allows me to ansible the indexer and dashboard. 



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A