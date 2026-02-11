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

4. Upload your ubuntu-25.10-live-server-amd64 ISO to your ISO folder in your datastore.

<img width="592" height="364" alt="image" src="https://github.com/user-attachments/assets/94e48e63-fec6-4ccd-ac68-3871c1013772" />

5. Navigate to Virtual Machines > Create / Register VM and create a VM with default settings. Ensure that you select thin provisioning on the hard disk, and attach the Ubuntu Server ISO.

<img width="901" height="353" alt="image" src="https://github.com/user-attachments/assets/a3a4be49-99d4-4fdf-9e99-a2074a3cdbe5" />

6. Once the VM has been created, power it on and boot into the installer. Create your admin user and install OpenSSH server. 

<img width="1119" height="379" alt="image" src="https://github.com/user-attachments/assets/23344358-c17f-4867-ad33-29085cf6075f" />

7. Once the installation is complete, select Reboot Now, remove the ISO, and select Host Device. In the box, ensure that your netplan file has DHCP enabled.

<img width="474" height="206" alt="image" src="https://github.com/user-attachments/assets/aa69b3fe-7965-4bdd-b5ca-0d3fa1d5462a" />

8. Power off the box, and take a snapshot called "Base". Now, you can use the scripts to clone all your VMs, make base VMs, and make linked clones off of those.


