The ESXi host evaluation license is only valid for 60 days. It is around that time in the semester where licenses are expiring. Since this isn't the first time I've had this issue, I have provided the following documentation on how to extend the license, as well as save all of your configurations and data.

## 1 - Exporting ESXi Configuration

First, we are going to export the host-level settings. This includes networking, storage, vSwitch configs, and host settings. It does not include VMs, which will stay on the datastore when we reinstall.

1. Log in to your ESXi Host Client. 

2. Navigate to Host > Actions > Services > Enable Secure Shell (SSH)

<img width="1380" height="308" alt="image" src="https://github.com/user-attachments/assets/952baa17-f87b-485b-a25a-503bcdc49ea0" />

3. From your device, SSH into your ESXi IP using your login information.

<img width="630" height="321" alt="image" src="https://github.com/user-attachments/assets/a943bb66-a36c-41ce-8cb2-941e9ab227c4" />

4. Run the following commands:

> vim-cmd hostsvc/firmware/sync_config

> vim-cmd hostsvc/firmware/backup_config

You should get the following output:

<img width="967" height="91" alt="image" src="https://github.com/user-attachments/assets/84334180-c330-4b48-aaf2-638a97941ce5" />

5. Paste the URL into your browser and it'll directly download the backup files. Ensure that you are replacing the * in the address with your ESXi IP. 