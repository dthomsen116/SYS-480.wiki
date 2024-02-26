Certainly! Here's the same information formatted within a markdown code block:

# PowerShell Script Functions

## 1. `480Test()`
- A Banner that Displays the author and other information

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/e9b3c340-2bb0-47e7-8b58-f07468453ee9)

## 2. `Connect-480([string] $server)`
- Connects to a vSphere server using the `Connect-VIServer` cmdlet.
- Checks if already connected and prints the server name if connected.

## 3. `Disconnect-480()`
- Disconnects from the currently connected vSphere server using `Disconnect-VIServer`.
- Checks if connected before disconnecting.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/e4e39744-2a71-4498-845e-4f14aee64527)

## 4. `Get-480Config([string] $config_path)`
- Reads and converts a JSON configuration file using `Get-Content` and `ConvertFrom-Json`.
- Created By Devin in the Video Linked within the Lab

# Select Functions
# Created for easy selection of main objects (Folders, Databases, VMs, Snapshot)

## 5. `Select-Folder()`
- Prompts the user to select a folder from a list.
- Returns the selected folder.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b5ff756e-b330-485b-bccb-457c83a71b10)


## 6. `Select-VM()`
- Prompts the user to select a virtual machine from a list.
- Returns the selected virtual machine.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/92a68e18-870b-4012-accb-8590a1f4c84e)

## 7. `Select-Datastore()`
- Prompts the user to select a datastore from a list.
- Returns the selected datastore.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/a56ac2b3-ed9d-49b0-af34-4aef2be49538)
> Have to fix the capacity but will be appended

## 8. `Select-Snapshot()`
- Prompts the user to select a snapshot from a list associated with a selected virtual machine.
- Returns the selected snapshot.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f92a8444-f11e-4990-83df-005366b01175)


## 9. `CreateClone()`
- Allows the user to create a full clone or linked clone of a virtual machine.
- Prompts for clone details such as name, folder, datastore, snapshot, etc.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/932cb38e-6e1b-4eb1-a8f3-32b3adc93bef)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/8cd94c87-10d0-4a0b-8cc4-2640e5191140)


## 10. `Terminate-VM()`
- Prompts the user to delete a virtual machine after confirming the folder and VM selection.
- Does not allow deletion from the "ProdEnv" folder.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/65ef5e49-d68b-43d5-8308-ae788d6ecc7c)


## 12. `changeNetwork()`
- Prompts for a VM to select then displays all available network options for that VM
- Allows the user to pick which adapter is used within the VM

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/b26224be-b55b-424c-be3e-be03ee4ffa8a)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f4edaf7b-047b-45dd-a1c6-c95fc1e9f319)


## 13. `editPower()`
- Allows the user to edit the power state (Power On/Off) of a virtual machine.
- Prints the current power state before and after the change.

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/d56c4c38-5f32-4d27-8dcf-94edefb2ff89)

