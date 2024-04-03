# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

Use 480Utils to spin up a new  2019-server (Linked Clone from your 2019 Server Base) which will be a Domain Controller for the BLUE network (dc-blue1)
Create a new 480Utils Function to set a static IP configuration on the new Windows VM (dc-blue1)

## Steps from the process
**Walkthrough the process of the lab**

### Step One: Make a Edit-IP function

- I had many difficulties with this mainly coming from the error message shown below. I was struggling with this error over the course of a day or two and luckily [CDB](https://github.com/cdbizzle) had a fix. Before showing the code and the error, I believe the issue stemmed from the method of input for the variables. I had tried to use the variables in the -ScriptBlock, but that had not worked so I tried to substitute the variables in and that didnt work either. The solution was to create the text block seprate and invoke the command using an edited version of that script file. 

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/8d148133-11ab-4154-a7dc-fed2fc453277)

- Still receiving errors from the code. At least they're new errors 🤷🏻 

- Invoking a Script, not a command 🤦🏻 

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/36f8fda2-2f38-4957-a179-d5bc6c5cf9e4)

- Mount, Install, Reboot, Etc

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b8711414-1866-474b-a893-104e0ae69a5c)

- The OS is windows, not unix, unsure how I got or resolve this error

-Worked alongside [Max B.](https://github.com/Berrym-tech) for a new solution:

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/15653cc5-6b29-4b9d-9128-cba8c955f714)

### Test

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/c1d7768d-fc52-45de-824c-a05b22eca8f2)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/cba72bb6-1a36-4ea6-86bf-71d342383be6)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/41ca9101-2d61-4e8e-bbaa-fad8d86d2871)



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A