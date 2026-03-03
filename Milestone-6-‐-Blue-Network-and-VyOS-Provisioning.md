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