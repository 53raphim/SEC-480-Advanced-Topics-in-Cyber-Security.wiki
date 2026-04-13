In this milestone you will deploy active directory domain services to our BLUE1-LAN using a combination of PowerCLI and Ansible.

### Server Linked Clone & Static IP

1. Since it's been a while, I had to import the modules and connect again.

<img width="933" height="110" alt="image" src="https://github.com/user-attachments/assets/a015f321-a8ba-497f-8d9d-f1f8cad43133" />

2. Run 480driver.ps1 to create a clone of server2019.base on BlueNet1 called dc-blue1.

<img width="712" height="255" alt="image" src="https://github.com/user-attachments/assets/d8919534-3d8b-42c6-b8d8-7effc54823a5" />

3. Use your Start-VM function to start the newly created VM.

<img width="657" height="145" alt="image" src="https://github.com/user-attachments/assets/2c994a6f-1eaf-475a-9a41-60679e42e3bb" />

4. In [480-utils.psm1](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/modules/480-utils/480-utils.psm1), add a new function for setting a static IP for Windows systems.

```
function Set-WindowsIP([string] $vmName, [string] $ip, [string] $subnet, [string] $gateway, [string] $dns, [string] $guestUser) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    $securePass = Read-Host "Enter guest password for '$vmName'" -AsSecureString
    $plainPass = [System.Net.NetworkCredential]::new("", $securePass).Password

    $script = "netsh interface ip set address name=`"Ethernet0`" static $ip $subnet $gateway`nnetsh interface ip set dns name=`"Ethernet0`" static $dns"

    Invoke-VMScript -VM $vm -ScriptText $script -GuestUser $guestUser -GuestPassword $plainPass -ScriptType Bat
    Write-Host -ForegroundColor Green "Static IP $ip set on '$vmName'."
}
```

5. In [480driver.ps1](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/480driver.ps1), restructure it to a menu and add a new section.

6. Run 480driver.ps1 and use the set Windows IP function.

### ADDS Deployment over Ansible

1. Create a [windows.yaml](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/windows.yml) inventory file.

2. Create a playbook for [dc-blue1](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/dc-blue1.yaml).

3. SSH into dc-blue1 and enter the following commands:

> cmd

> winrm set winrm/config/service/auth @{Basic="true"}

> winrm set winrm/config/service @{AllowUnencrypted="true"}

4. Run the playbook using ansible-playbook -i windows.yml dc-blue1.yaml

5. Verify by SSHing in and running the following commands:

> hostname

> whoami

> Get-ADGroupMember -Identity "Domain Admins"

> Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE1,DC=LOCAL' | Format-Table Name

