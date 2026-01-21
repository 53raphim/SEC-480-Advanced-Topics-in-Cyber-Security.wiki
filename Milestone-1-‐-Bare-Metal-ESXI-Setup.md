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

2. Set a static IP address with your given ESXI IP address. Apply the changes and restart the management network.

<img width="628" height="295" alt="{28C7B033-75FD-420C-9817-F822AEE81BC7}" src="https://github.com/user-attachments/assets/a64090a4-7225-4cf8-9676-9d6975e73276" />

3. Ensure that the screen says your proper IP address that you assigned.

<img width="405" height="79" alt="{97A0196D-3ED2-4BCC-9599-75190A58EECE}" src="https://github.com/user-attachments/assets/f135b69d-472e-425e-826a-b6e693530af4" />

4. Given the IP you assigned is correct, enter that IP address into your browser. You should be able to see the VMware ESXi interface.

<img width="449" height="440" alt="{32F86296-AB24-41B5-B39B-124FD68D99A8}" src="https://github.com/user-attachments/assets/7a436124-1f14-4371-8fcc-3d02d0a225ec" />

## VMware ESXi Configuration

1. 