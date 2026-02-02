You have been assigned your own physical server, located in a tiny data center in Freeman. Your job will be to access and install ESXi 8.x on this server and deploy basic services such as networking, firewall and a management virtual machine.

## Installing ESXi

1. Plug a USB into your computer. Open Rufus and install the ESXI ISO from the Cyber-Share drive. Note that you need to copy the ISO from the Cyber-Share drive to your local user folder in order to be able to add it to Rufus.

<img width="461" height="577" alt="{636EE6D5-2F7B-41F4-9B01-E9475FE61AB2}" src="https://github.com/user-attachments/assets/56020ed6-58f9-4004-8648-f2603c751727" />

2. Plug the USB into your server. Access your IPMI through your given IP address and go to iKVM. Access the console.

<img width="667" height="234" alt="{46D0F399-893A-475D-8626-0BE33A26347E}" src="https://github.com/user-attachments/assets/0ca76025-09ed-46ae-b568-f0573f6673fe" />

3. Reboot through the Power Control tab, wait for it to load, enter boot menu and select your ISO.

<img width="164" height="165" alt="{A164D24F-84BE-4BEE-ACE6-C88F8B8EA9D5}" src="https://github.com/user-attachments/assets/d21d3ad8-da0f-40b8-8793-97031b6a8fe8" />

4. Continue with the ESXi installation.

<img width="492" height="222" alt="{9B372EA1-37C1-405B-97E0-0D4DA8F35753}" src="https://github.com/user-attachments/assets/9fba83ca-6921-46dc-aa60-b488e2dc1ff5" />

5. Remove the USB and reboot!

<img width="419" height="146" alt="{22F08B75-A9A2-4F5B-B962-93CA259FFCD5}" src="https://github.com/user-attachments/assets/4e3ae3e6-8d87-46da-a92f-0a660bd9dee6" />

## Configuring the Management Network

1. In the console, hit F2 and enter your password. Then, go to Configure Management Network.

<img width="767" height="335" alt="{4BA40988-40D5-4DF2-B297-20A8C9FBEEBF}" src="https://github.com/user-attachments/assets/def99e1c-e250-4222-b16e-e43c638741d3" />

2. Set a static IP address with your given ESXI IP address. Change your hostname as well. Apply the changes and restart the management network.

<img width="628" height="295" alt="{28C7B033-75FD-420C-9817-F822AEE81BC7}" src="https://github.com/user-attachments/assets/a64090a4-7225-4cf8-9676-9d6975e73276" />

<img width="634" height="273" alt="{DD5E50BD-65A0-4C1A-8D67-78A912B60EF6}" src="https://github.com/user-attachments/assets/16f09a6e-e8b1-4a6a-bca6-21e428892346" />

3. Ensure that the screen says your proper IP address that you assigned.

<img width="405" height="79" alt="{97A0196D-3ED2-4BCC-9599-75190A58EECE}" src="https://github.com/user-attachments/assets/f135b69d-472e-425e-826a-b6e693530af4" />

4. Given the IP you assigned is correct, enter that IP address into your browser. You should be able to see the VMware ESXi interface.

<img width="449" height="440" alt="{32F86296-AB24-41B5-B39B-124FD68D99A8}" src="https://github.com/user-attachments/assets/7a436124-1f14-4371-8fcc-3d02d0a225ec" />

## VMware ESXi Configuration

1. In the VMware ESXi interface, log in with root and your chosen password.

<img width="1185" height="410" alt="{D5DE94FD-0441-47D0-B9BC-CCC4A7CBA95B}" src="https://github.com/user-attachments/assets/33051d88-c8d0-44dd-809e-8c636fcf71fd" />

2. If you have a second drive (like I did and most do), go to the Datastores tab, create a new datastore, and select default options for all.

<img width="1183" height="150" alt="{30617321-F9C3-4B82-A01C-743DB55D15E3}" src="https://github.com/user-attachments/assets/c50ff2a0-824c-4cab-94bf-2a58976cc48d" />

3. Select the second datastore you just added, select Datastore browser at the top, and make a new directory called ISOs.

<img width="176" height="34" alt="{3E7FF273-2911-4B8A-ADDB-7A43B5602DE1}" src="https://github.com/user-attachments/assets/8c8f97f8-0d8b-4188-9e2a-49af5b37527d" />

<img width="739" height="367" alt="{2D8E0E6C-D7CF-4B3D-90BF-D0683D8A3BDD}" src="https://github.com/user-attachments/assets/c852c96d-7a3d-49ec-96da-6e79415f5f5d" />

4. Select Upload in the ISOs folder and upload the ISOs you need. For this lab, I added xubuntu and vyos. This will take a minute to upload.

<img width="377" height="149" alt="{40276845-21BA-4AAD-B558-5E0ED149C48C}" src="https://github.com/user-attachments/assets/acc0dcf0-3113-49ae-bbca-ea11df091cc3" />

5. In the Networking tab, select the Virtual Switches tab in the top row. Add a standard virtual switch named 480-WAN.

<img width="795" height="350" alt="{B89A00C4-0DC1-48F2-922E-ED49DC6C21B1}" src="https://github.com/user-attachments/assets/9dcc3efd-fa59-48cd-9ebb-e1714edcc5c7" />

6. Go back to the Networking tab, select Port Groups, and add a port group. This will also be named 480-WAN and use the virtual switch 480-WAN.

<img width="478" height="296" alt="{04B74F86-951C-4D69-AD72-D5D2A3E68B81}" src="https://github.com/user-attachments/assets/535e3ffc-4677-4ee0-8320-eb5a8a5bd288" />

7. Select the Virtual Machines tab and select Create / Register VM. Select Next, since you're creating a virtual machine. Name it 480-fw and copy the following configuration settings:

<img width="665" height="327" alt="{146CEE82-1F20-4D87-B65B-BA869D29A2B4}" src="https://github.com/user-attachments/assets/d3d29c8d-c4e4-4a80-9e41-e35f22a64d09" />

8. Put the VM on datastore2.

<img width="681" height="310" alt="{093624A3-61A0-40E8-9E0B-1537D521BC1F}" src="https://github.com/user-attachments/assets/a90738ce-d15e-48b6-91fe-c86d7c4eca18" />

9. Make sure the hard disk is thin provisioned.

<img width="475" height="79" alt="{3FA94C84-F6B5-4888-97B0-806190F64563}" src="https://github.com/user-attachments/assets/dd77c7f7-ad84-48b9-aebb-a6a314a06760" />

10. Add a network adapter, and configure both for VM Network. This is because we will need to grab DHCP IPs.

11. For the CD/DVD Drive, select the vyos ISO you uploaded.

<img width="630" height="60" alt="{723333B7-ABB7-487B-BDFF-94BC5031697F}" src="https://github.com/user-attachments/assets/03cfc22d-d3eb-4c7d-a937-566cb1f8cf1c" />

12. Confirm and create the VM. It might take a few minutes to load.

13. Select the VM you created and enter the console. It should be booting vyos now.

<img width="635" height="499" alt="{EF7FBE8D-4CB5-4354-B507-E10D51317CD5}" src="https://github.com/user-attachments/assets/9eb483ac-406d-45ce-a817-a98a61ed3ca3" />

14. Once it boots, login with default "vyos/vyos" and enter "install image" into the console. The ISO you uploaded was most likely a rolling image, which means it needs to be installed again. Select "Yes" to continue. Go through all defaults and "yes"es. Reboot once you're done.

<img width="87" height="46" alt="{1E51FD8E-6789-4B61-A5B5-C27F9C7AF044}" src="https://github.com/user-attachments/assets/e286c145-b2c3-4ba4-9093-b36d7a7eafc7" />

15. In vyos, enter the following commands:

> configure

> show interfaces

> delete interfaces ethernet eth0 hw-id

> delete interfaces ethernet eth1 hw-id

> commit

> save

> set interfaces ethernet eth0 address dhcp

> set service ssh listen-address 0.0.0.0 

> commit 

> save

> exit

> poweroff

16. Wait for it to reboot. Take a snapshot of the VM since this will be your base. In the settings, change the second network adapter to be for 480-WAN. Reenter the VM through the ESXi host client. 

<img width="658" height="85" alt="{32D32F35-9FBD-4A71-A7C2-91E370891F10}" src="https://github.com/user-attachments/assets/2772418d-34b7-41c6-9676-721a9c1f9cdb" />

17. In vyos, log in and enter the following commands:

> show interfaces

> configure

> delete interfaces ethernet eth0 address dhcp

> set interfaces ethernet eth0 address 192.168.3.X/24 # This is your fw-eth0 IP!!!

> commit

> save

> ping 192.168.3.250 # This is the default gateway for the room!!! If it works, that means you have proper networking!

> set protocols static route 0.0.0.0/0 next-hop 192.168.3.250

> set interfaces ethernet eth0 description CYBERLAB

> set interfaces ethernet eth1 description 480-WAN

> set interfaces ethernet eth1 address 10.0.17.2/24 # This is your internal fw-eth1 IP. Everyone should have the same one since it's internal.

> set system name-server 192.168.4.4

> set system name-server 192.168.4.5

> set service dns forwarding listen-address 10.0.17.2

> set service dns forwarding allow-from 10.0.17.0/24

> set service dns forwarding system

> set nat source rule 10 source address 10.0.17.0/24

> set nat source rule 10 outbound-interface eth0

> set nat source rule 10 translation address masquerade

> set system host-name 480-fw

> commit

> save

18. You should be able to ping google.com now from your vyos box. If it doesn't work, go back and troubleshoot. 

<img width="718" height="205" alt="{8B6223D3-BE66-47C2-80FA-B5F57BB27F90}" src="https://github.com/user-attachments/assets/cd1b6219-cfd6-4123-b96e-58a896925402" />

19. Next, we are making an xubuntu VM. In the Virtual Machines tab, Select Create / Register VM, hit next, and use the following configuration options:

<img width="670" height="256" alt="{7019FD82-73D6-4C49-A265-F2A552860691}" src="https://github.com/user-attachments/assets/f7af98eb-e713-437e-b0c2-6c85be43328a" />

20. Put it on datastore2.

<img width="679" height="314" alt="{94AAD03A-2DAC-44CC-B8FB-87B6C369C2CA}" src="https://github.com/user-attachments/assets/a8f41f4f-dc7c-4859-afef-35a4e5ae16cf" />

21. Add 2 CPU cores, 3 GB RAM, and 30 GB storage in the hard disk. Make sure to thin provision it. Set the network adapter to VM Network and attach the datastore ISO for xubuntu. We are using VM Network first so we have initial internet access to configure the box. Finish and create the VM.

22. Enter the VM and select the default option. It may take a while to load on a black screen. Don't restart it, this is normal. Go through the installation process for Xubuntu, then once it restarts, remove the ISO from the CD/DVD and select the host device.

<img width="520" height="189" alt="{58E0ED4D-405E-4EFB-B4CE-ED42FAB7C751}" src="https://github.com/user-attachments/assets/2b4e3819-8254-427f-8028-97201ccb1dce" />

23. Power on the Ubuntu VM, open a Firefox tab and look up github.com/gmcyber/rangecontrol. Select the folder src > scripts/base-vms then ubuntu-desktop.sh. Copy all of it.

<img width="639" height="354" alt="{6D3385F8-B73A-4857-A72D-8712C1D76D4C}" src="https://github.com/user-attachments/assets/dc96dbd2-1869-4fa7-8460-f7491b39eb34" />

24. In a command prompt, type "sudo -i". Paste the commands into the elevated command prompt. Select "Y" and hit enter when needed. Once the tasks have completed, enter "shutdown -h now".

25. While it reboots, edit the VM and change the network adapter from VM Network to 480-WAN. Remove the ISO and set it to use the host device. Take a base snapshot as well. Re-enter the VM, it will take a while to load in. I thought mine was broken at first since it had a weird error, but it eventually loaded. The error does not seem to affect system functionality.

<img width="651" height="42" alt="{A2D4CB72-D6C3-474E-AFB0-72EDCCA2E8D5}" src="https://github.com/user-attachments/assets/aad298b9-3863-4bfc-b40d-bf5a68e5134b" />

26. If your network connection names are messed up like the following image, grab the name of your connection from the "ip addr" command and cd to /etc/netplan to find your network configuration file and edit from there.

<img width="278" height="108" alt="image" src="https://github.com/user-attachments/assets/a6c02075-9c65-4581-b811-0ae6cec76981" />

27. In the network configuration file, assign the appropriate IP addresses. Once you're done, run *sudo netplan apply* for the changes to populate.

<img width="343" height="198" alt="image" src="https://github.com/user-attachments/assets/9bd9b5fe-8c94-43ef-b473-c79122e12d4d" />

28. Ensure that your connections are properly configured by pinging google and tracepath'ing to champlain.edu with 4 hops. You should be all set!