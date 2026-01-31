Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

1. Upload a Win Server 2019 ISO to your datastore.

<img width="561" height="205" alt="{DF7DC141-051E-4FD7-84E8-30FE2C6F1EF4}" src="https://github.com/user-attachments/assets/6f09a24e-25a9-4be0-99dc-b5ea967a3817" />

2. Using the ISO you just installed, create a VM with 2 CPU cores, 4 GB RAM, 90 GB HDD, and a network adapter on the VM Network. Also ensure to thin provision the disk. Add the ISO as the CD / DVD Drive.

<img width="579" height="342" alt="{ECB45A66-EBB9-4494-9E54-E757F9C75A08}" src="https://github.com/user-attachments/assets/4cd0745c-af51-4a27-81e5-19729b3f0df7" />

3. Once the VM is created, enter the console. Boot through the ISO and install Windows Server 2019. Select "Custom" and choose the empty drive to install it onto.

<img width="528" height="293" alt="{B7C3AB6E-6A1B-42F7-9BB0-DAFF7A8AA82A}" src="https://github.com/user-attachments/assets/7f686cb0-31fc-4330-a5f7-b389ee677f67" />

4. Do not set an admin password yet. Hit CTRL + SHIFT + F3 to enter audit mode. This should log you in.

<img width="735" height="298" alt="{C145CB62-3F1C-4138-BF10-84E0F94EFEC6}" src="https://github.com/user-attachments/assets/e4c1a445-717d-4d9c-a8a3-39a0d25b3b0a" />

5. In an elevated PowerShell tab, enter 'sconfig'.

<img width="581" height="503" alt="{DC87ADAB-8FA6-43C8-B282-3B1DC638770B}" src="https://github.com/user-attachments/assets/80037f2d-f109-4ca1-8773-cec9fe1699de" />

6. Change the settings for manual windows updates (Option 5), timezone to EST (Option 9), and install ALL updates one at a time (Option 6). The updates will take a while. There will be a lot to install, requiring multiple reboots. If it gets stuck for a while, try hitting a key or two to see if it moves.

<img width="968" height="477" alt="{48ABC05E-2426-4310-A08B-10EDF5AE5BE0}" src="https://github.com/user-attachments/assets/4a236455-46e1-454b-8117-d558e808c9d2" />

7. Back in the ESXi Host Client, select the VM settings > Guest OS > Install VMWare Tools

<img width="437" height="281" alt="image" src="https://github.com/user-attachments/assets/c7785b2c-f076-46f3-8ab8-704fe47c39dc" />

8. This should mount the drive in your VM. Run the setup application. Restart your VM.

<img width="769" height="278" alt="image" src="https://github.com/user-attachments/assets/ea3db6bb-3e07-441a-9f8c-d1b3bab9f87a" />

9. Go to https://tinyurl.com/480sysprep and run each line in an elevated Powershell session. The power config lines can be skipped. Reboot before running ‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’. Once the last command has finished running, wait for it to load.

10. Shut down the VM. Go to Actions > Edit Settings and remove the CD/DVD Drive. Then, go to Actions > Snapshot > Take Snapshot and take a base snapshot for the VM.

<img width="743" height="73" alt="image" src="https://github.com/user-attachments/assets/0e39537a-1a25-4eeb-ad4f-9d7eb1259156" />

<img width="426" height="150" alt="image" src="https://github.com/user-attachments/assets/b1972208-0951-4c8e-aab4-9c8cfd6f7b0e" />

11. Start up the VM again, change the password when prompted, and change the Network Adapter to 480-WAN. Set a static IP of 10.0.17.4 as well as a hostname of dc1. Set the DNS and gateway to point to 10.0.17.2 as well. Restart the computer so all the changes apply.

<img width="392" height="452" alt="image" src="https://github.com/user-attachments/assets/4c16b0ba-3b3b-4212-840c-becfe28b06fe" />

<img width="620" height="49" alt="image" src="https://github.com/user-attachments/assets/4b97342d-9fd6-4332-aeed-f44b26a9e7f3" />

12. From your xubuntu box, log in and open an elevated command prompt. SSH into the dc01 box using the command "ssh Administrator@10.0.17.4" and enter the password you configured. Then, to configure the AD, enter the following commands (replacing seraphim with your name):

> powershell

> Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

> Install-ADDSForest -DomainName "seraphim.local" -DomainNetbiosName "SERAPHIM" -InstallDns -Force

> Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.0.17.4

> Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "seraphim.local" -IPv4Address 10.0.17.3

> Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "seraphim.local" -IPv4Address 10.0.17.2

> Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "seraphim.local" -IPv4Address 10.0.17.100

> Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"

> Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.seraphim.local"

> Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.seraphim.local"

> Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.seraphim.local"

> Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc01.seraphim.local"

> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

> Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

> Install-WindowsFeature -Name DHCP -IncludeManagementTools

> Add-DhcpServerInDC -DnsName "dc01.seraphim.local" -IPAddress 10.0.17.4

> Add-DhcpServerv4Scope -Name "480-WAN-Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

> Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2

> Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4

> New-ADUser -Name "seraphim-adm" -SamAccountName "seraphim-adm" -UserPrincipalName "seraphim-adm@seraphim.local" -AccountPassword (ConvertTo-SecureString "PASSWORDGOESHERE!!!" -AsPlainText -Force) -Enabled $true -PasswordNeverExpires $true

> Add-ADGroupMember -Identity "Domain Admins" -Members "seraphim-adm"

13. To verify the setup is complete, use the following commands:

> Get-ADDomain

> Get-DnsServerResourceRecord -ZoneName "seraphim.local"

> Get-DhcpServerv4Scope

> Get-ADUser -Filter *