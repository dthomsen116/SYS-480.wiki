# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

Research and identify which SIEM you will install

Research and find installation documentation for that SIEM, please consider:
> - Which OS is it for (you will need to deploy server(s) to run it - so anything you have a base VM for might be a good choice)?
> - Is the documentation current? (look for a reputable source that is recent)
> - Can you find some consistency among the documentation from multiple sources?
> - Make sure to have both server and agent install documentation


## Steps from the process
**Walkthrough the process of the lab**

### **List what SIEM you will use, what server OS and which agent on the BLUE network you will use**

|**SIEM**|**OS**|**BLUE NET**|
|---|---|---|
|[Wazuh](https://wazuh.com/)| Recommended for CentOS| BlueFW-01|


### **List/link the install guide(s) that you will use**

- [Wazuh Server Install](https://documentation.wazuh.com/current/installation-guide/wazuh-server/index.html)

- [Wazuh Agent Install](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)

- [Wazuh Dashboard Installation](https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/installation-assistant.html) 

### **Outline the server and agent install steps as it will be valuable for building your Ansible playbooks**

1. Install the Wazuh Server on Blue-FW-01
2. Install the Wazuh Dashboard on MGMT
3. Install the Agents to the other machines within the network

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Hopefully the install and integration goes smoothly...

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A