The intersection between Virtual Machine Automation and Physical Networking is interesting.  How do you provision a system that is meant to be on another network?  We will use a combination of PowerCLI to control the network the virtual machines are on and Ansible to adjust the actual virtual machine OS settings after deployment or ‘post-provisioning’.

### BlueX Networking

1. In 480-utils.psm1, add a new function called New-Network that creates a virtual switch and portgroup.

```
function New-Network([string] $esxi, [string] $switchName, [string] $portGroupName) {

    do {
        $vmhost = Get-VMHost -Name $esxi -ErrorAction SilentlyContinue
        if (-not $vmhost) {
            Write-Host -ForegroundColor Red "ESXi host '$esxi' not found. Try again."
            $esxi = Read-Host "Enter ESXi host"
        }
    } while (-not $vmhost)

    $vswitch = Get-VirtualSwitch -VMHost $vmhost -Name $switchName -ErrorAction SilentlyContinue
    if (-not $vswitch) {
        $vswitch = New-VirtualSwitch -VMHost $vmhost -Name $switchName
        Write-Host -ForegroundColor Green "Virtual switch '$switchName' created."
    } else {
        Write-Host -ForegroundColor Yellow "Virtual switch '$switchName' already exists."
    }

    $pg = Get-VirtualPortGroup -VMHost $vmhost -Name $portGroupName -ErrorAction SilentlyContinue
    if (-not $pg) {
        New-VirtualPortGroup -VirtualSwitch $vswitch -Name $portGroupName | Out-Null
        Write-Host -ForegroundColor Green "Port group '$portGroupName' created on '$switchName'."
    } else {
        Write-Host -ForegroundColor Yellow "Port group '$portGroupName' already exists."
    }
}
```

2. Add another function called Get-IP to get the IP, mac address, and first interface of a named VM. See updated [480-utils.psm1](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/modules/480-utils/480-utils.psm1) for reference. Note that in order to get the IP, your VM will need VMWare Tools on, so you'll need to install it on the box.

```
function Get-IP([string] $vmName) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    $adapter = Get-NetworkAdapter -VM $vm | Select-Object -First 1
    $ip = $vm.Guest.IPAddress[0]

    if ($adapter) {
        Write-Host -ForegroundColor Green "VM:  $($vm.Name)"
        Write-Host -ForegroundColor Green "MAC: $($adapter.MacAddress)"
        Write-Host -ForegroundColor Green "IP:  $ip"
    } else {
        Write-Host -ForegroundColor Red "No network adapter found on '$vmName'."
    }
}
```

### BlueX-fw and more utility functions

1. Run your cloning script to clone your VyOS base and name it BlueX-fw, replacing X with your super number. For example, mine will be Blue10-fw. Leave the VM powered off.

2. Make two new functions in 480-utils.psm1 for starting and stopping VMs.

```
function Start-MyVM([string] $vmName) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    if ($vm.PowerState -eq "PoweredOn") {
        Write-Host -ForegroundColor Yellow "VM '$vmName' is already powered on."
    } else {
        Start-VM -VM $vm | Out-Null
        Write-Host -ForegroundColor Green "VM '$vmName' has been powered on."
    }
}

function Stop-MyVM([string] $vmName) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    if ($vm.PowerState -eq "PoweredOff") {
        Write-Host -ForegroundColor Yellow "VM '$vmName' is already powered off."
    } else {
        Stop-VM -VM $vm -Confirm:$false | Out-Null
        Write-Host -ForegroundColor Green "VM '$vmName' has been powered off."
    }
}
```

3. Make a new function for setting a VM's network adapter. Again, see updated [480-utils.psm1](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/modules/480-utils/480-utils.psm1) for reference.

```
function Set-Network([string] $vmName, [string] $network, [int] $adapterIndex = 0) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    do {
        $net = Get-VirtualNetwork -Name $network -ErrorAction SilentlyContinue
        if (-not $net) {
            Write-Host -ForegroundColor Red "Network '$network' not found. Try again."
            $network = Read-Host "Enter network name"
        }
    } while (-not $net)

    $adapter = Get-NetworkAdapter -VM $vm | Select-Object -Index $adapterIndex
    if (-not $adapter) {
        Write-Host -ForegroundColor Red "No adapter found at index $adapterIndex on '$vmName'."
        return
    }

    Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName $network -Confirm:$false | Out-Null
    Write-Host -ForegroundColor Green "Adapter $adapterIndex on '$vmName' set to '$network'."
}
```

### Ansible Ping

1. Inside xubuntu-mgmt, open a terminal and enter the following commands:

> sudo apt update

> sudo apt install ansible -y

> ansible --version

2. In your class directory, create a directory for ansible. Make an inventory file and add VMs to it.

> mkdir -p /ansible

> cd ansible/

> nano inventory



3. Still inside the ansible directory, create a .gitignore file and enter your inventory file. This will prevent sensitive information and credentials from being passed to GitHub.

<img width="723" height="121" alt="image" src="https://github.com/user-attachments/assets/006494c1-1597-4892-baf2-b7f9fcff4bac" />

4. Create an ansible config file.

> nano /ansible/ansible.cfg

<img width="705" height="131" alt="image" src="https://github.com/user-attachments/assets/6369bc6b-ccf3-4a30-acf9-623b8eeae174" />

4. Run an ansible ping. If it fails, you may need to install ssh.

> sudo apt install openssh-server -y

> sudo systemctl enable ssh

> sudo systemctl start ssh

> ansible all -m ping

<img width="1251" height="209" alt="image" src="https://github.com/user-attachments/assets/1a5f88b6-4554-4ad4-a186-b427c08f8edc" />
