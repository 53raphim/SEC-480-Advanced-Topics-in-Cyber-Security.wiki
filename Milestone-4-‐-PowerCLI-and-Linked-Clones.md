In this milestone we will install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc01, xubuntu, and vyos.

1. Install all the dependencies for PowerCLI and Ansible using [this guide](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/).

2. Enter "pwsh" to enter the Powershell CLI. Following [this guide](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots/), enter "sudo nano basevms.ps1" and enter the following commands:
                                                           
```#Prompts for variables
$sourceVM = Read-Host "Enter the name of the VM to clone"
$snapshotName = Read-Host "Enter the snapshot to use for the base image"
$newVMName = Read-Host "Enter the name for the new VM"

#Connecting to server
$vserver = "vcenter.seraphim.local"
$username = "seraphim-adm@seraphim.local"
$password = "YOURPASSWORDHERE"
Connect-VIServer -Server $vserver -User $username -Password $password

#Source VM
$vm = Get-VM -Name $sourceVM
$snapshot = Get-Snapshot -VM $vm -Name $snapshotName
$vmhost = Get-VMHost -Name "192.168.3.210"
$ds = Get-DataStore -Name "datastore2-super10"
$linkedName = "{0}.linked" -f $vm.name

#Create temp VM
$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

#Create full VM
$newvm = New-VM -Name $newVMName -VM $linkedvm -VMHost $vmhost -Datastore $ds

#Create new snapshot
$newvm | new-snapshot -Name "Base"

#Cleanup temp linked clone
$linkedvm | Remove-VM
```

3. Since your VMs and snapshots may have different names, I decided to have it so you enter the names instead of hard-coding it each time. Make sure you change all hard-coded variables to fit the specific names of your server. For example, your datastore will have a different name than mine. Next, enter "sudo nano linkedclones.ps1" and enter the following text:

```#Prompts for variables
$sourceVM = Read-Host "Enter the name of the VM to clone"
$snapshotName = Read-Host "Enter the snapshot to use for the base image"
$newVMName = Read-Host "Enter the name for the new VM"

#Connecting to server
$vserver = "vcenter.seraphim.local"
$username = "seraphim-adm@seraphim.local"
$password = "YOURPASSWORDHERE"
Connect-VIServer -Server $vserver -User $username -Password $password

#Source VM
$vm = Get-VM -Name $sourceVM
$snapshot = Get-Snapshot -VM $vm -Name $snapshotName
$vmhost = Get-VMHost -Name "192.168.3.210"
$ds = Get-DataStore -Name "datastore2-super10"

#Create linked clone
$linkedvm = New-VM -LinkedClone -Name $newVMName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

#Add proper network adapter
Get-NetworkAdapter -VM $linkedvm | Remove-NetworkAdapter -Confirm:$false
New-NetworkAdapter -Vm $linkedvm -NetworkName "480-WAN" -StartConnected -Type Vmxnet3
```

4. 