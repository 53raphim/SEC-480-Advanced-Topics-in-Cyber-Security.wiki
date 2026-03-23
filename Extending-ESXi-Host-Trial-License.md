The ESXi host evaluation license is only valid for 60 days. It is around that time in the semester where licenses are expiring. Since this isn't the first time I've had this issue, I have provided the following documentation on how to extend the license. Shoutout to Sam for providing a [reference](https://blog.matrixpost.net/extend-esxi-hosts-trial-evaluation-license-expiration/).

## 0 - Exporting ESXi Configuration (Optional)

If you're anxious like me and want to back up your host-level configurations, here are the steps to do so. This includes networking, storage, vSwitch configs, and host settings. It does not include VMs, which will stay on your datastore.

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

Note that if you wanted to import the backup file, all you'd have to do is SCP it into your ESXi's /tmp/ directory and run the following command:

> vim-cmd hostsvc/firmware/restore_config /tmp/configBundle-[hostname].tgz

## 1 - Resetting the ESXi Trial License

0. If you backed up your host-level configs, you can skip to step 3.

1. Log in to your ESXi Host Client. 

2. Navigate to Host > Actions > Services > Enable Secure Shell (SSH)

<img width="1380" height="308" alt="image" src="https://github.com/user-attachments/assets/952baa17-f87b-485b-a25a-503bcdc49ea0" />

3. From your device, SSH into your ESXi IP using your login information.

<img width="630" height="321" alt="image" src="https://github.com/user-attachments/assets/a943bb66-a36c-41ce-8cb2-941e9ab227c4" />

4. To delete the expired license file, run the following command:

> rm -r -f /etc/vmware/license.cfg

5. Next, restore the fresh license from the backup copy:

> cp /etc/vmware/.#license.cfg /etc/vmware/license.cfg

6. Next, restart the ESXi management agent.

> /etc/init.d/vpxa restart

7. Verify the new 60-day expiration date:

> vim-cmd vimsvc/license --show | grep expirationDate

<img width="574" height="53" alt="image" src="https://github.com/user-attachments/assets/b31738e4-7ee5-43c6-9dff-033e7d9ad248" />

8. In your xubuntu-mgmt box, you may have to re-add the host on the vCenter interface. I removed mine and re-added it to regain connection.