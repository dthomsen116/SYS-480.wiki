# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

## Steps from the process
**Walkthrough the process of the lab**

### 1.License VSphere

> - Register for a Vsphere License using the instructions linked: [HERE](https://github.com/dthomsen116/SYS-480/blob/main/LabDocs/CNCS%20VMware%20Academy%20-%20Software%20License%20Instructions.pdf)
> - Basic Steps: Register for a VMWARE acct
> - Request a License for VSphere and VCenter
> - Apply them to the ESXI and Vcenter

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/814c1ea4-4950-4613-b2af-05e05b026f17)

### 2. Install [VSCode](https://code.visualstudio.com/download) and Powershell Extension

### 3. Set up the environment

> - Create a module folder in the working environment (/modules/480-utils)
> - Run the NewModule-Manifest CMD

> ```bash
> New-ModuleManifest -Path .\480-utils.psd -Author dthomsen116 -CompanyName SYS-480 -RootModule '480-utils.psm1' -Description 'vsphere automation module for SYS-480'
> ```

> - Set the $env path
```bash
code $profile
$envPSModulePath = $envPSModulePath = '<DIRECTORY TO WORKING ENV>'
```

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/c72f3daf-c130-4227-b7e4-95b0974baa6e)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f8928eeb-fe65-4498-9d91-cf6793c55db8)

### 4. Begin creation of a Script and a Driver File:

## **Script Description:** [HERE](https://github.com/dthomsen116/SYS-480/wiki/Script-Description-Mod-5)

## **Script Link:** [HERE](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/480-utils/480-utils.psm1)

## **Driver Description:** [HERE](https://github.com/dthomsen116/SYS-480/wiki/Driver-File-Description)

## **Driver Link:** [HERE](https://github.com/dthomsen116/SYS-480/blob/main/480driver.ps1)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A