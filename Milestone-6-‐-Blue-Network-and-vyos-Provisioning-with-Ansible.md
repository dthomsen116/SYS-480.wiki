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

1) Create more functionality for the script:

> - Gather Network Information

```bash
function Get-NetworkInfo(){
    $vm = Select-VM
    $guest = Get-VMGuest -VM $vm
    $network = Get-NetworkAdapter -VM $vm
    

    $i = 0
    foreach($adapter in $network){
        $name = $adapter.Name
        $ip = $guest.IPAddress[$i] | Where-Object { $_ -match '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' }
        $mac = $adapter.MACAddress
        $subnet = $adapter.SubnetMask

        Write-Host -ForegroundColor Cyan "Network Information for $($vm.Name)"
        Write-Host -ForegroundColor DarkCyan "Network Name: $name"
        Write-Host -ForegroundColor DarkCyan "IP Address: $ip"
        Write-Host -ForegroundColor DarkCyan "MAC Address: $mac"
        Write-Host -ForegroundColor DarkCyan "Subnet: $subnet"
        $i++
    }
}
```

> - Create a New Virtual Switch and Port Groups
```bash
function New-Network(){
# creates a new virtual Switch and port group
    $vswitch = Read-Host "Enter the name of the new vSwitch: "
    $vmHost = (Get-VMHost).Name
    $switch = New-VirtualSwitch -VMHost $vmHost -Name $vswitch -ErrorAction Stop
    Write-Host -ForegroundColor Green "New vSwitch $vswitch created on $vmHost"

    $portName = Read-Host "Enter the name of the new port group name:"
    New-VirtualPortGroup -VirtualSwitch $vswitch -Name $portName -ErrorAction Stop
    Write-Host -ForegroundColor Green "New port group $portName created on $vswitch"
}
```
### 2) Sysprep A Vyos Base For cloning

> - Link found [HERE](https://greenmountaincyber.com/docs/topics/vmware/base-vms/vyos)

> - Clone the Machine and make a bluefw-01 using script

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/11d6ca89-10d8-4bb8-8b2b-745033d93921)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/28167043-e264-4902-a7bf-831f2dfae73a)

### Powerstate Function (already had but necessary for deliverables)

```
function editPower(){
    try{
        $vm=Select-VM
        if ($vm.PowerState -eq "PoweredOn") {
            Write-Host -ForegroundColor Green "$($vm.name) - Powered On"
            }   
        else {
            Write-Host -ForegroundColor Red "$($vm.name) - Powered Off"
            }

        Write-Host -ForegroundColor DarkCyan "1 - Power On"
        Write-Host -ForegroundColor DarkCyan "2 - Power Off"
        $power_state= Read-Host "Select a Power State by number"
            if ($power_state -eq "1"){
                Start-VM -VM $vm -Confirm:$false
                Write-Host -ForegroundColor Green "VM $($vm.Name) powered on"
            }
            elseif ($power_state -eq "2"){
                Stop-VM -VM $vm -Confirm:$false
                Write-Host -ForegroundColor Green "VM $($vm.Name) powered off"
            }
            else{
                continue
            }
        }catch{
            Write-Host -ForegroundColor Red "Error editing Power State"
        }
}
```

# Create a funtion to change the network adapter in a VM (done as extra credit last milestone)
```bash
function changeNetwork(){
    $vm = Select-VM
        
    Write-Host -ForegroundColor Cyan "Listing all networks:"
    $allnw = Get-VirtualNetwork
    $index = 1
    Write-Host ""
    Write-Host "Select a Network"
    foreach ($n in $allnw){
        Write-Host -ForegroundColor Cyan [$index] $n.Name
        $index++
    }
    $newNetwork = Read-Host "Enter the number of the new network for the VM"
    if ($newNetwork -eq "1"){
        $newNetwork = $allnw[0].Name
    }
    else{
        $newNetwork = $allnw[$newNetwork-1].Name
    }
    
    $networkAdapter = $vm | Get-NetworkAdapter
    Set-NetworkAdapter -NetworkAdapter $networkAdapter -NetworkName $newNetwork
}  
```

Installing ansible and Pinging (already installed ansible dependencies in prior milestone)

![image](https://github.com/dthomsen116/SYS-480/assets/71229951/f5fff2f2-ff27-4fb6-aa64-fb497f494f79)




## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A