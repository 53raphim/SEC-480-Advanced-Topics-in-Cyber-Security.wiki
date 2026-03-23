The ESXi host evaluation license is only valid for 60 days. It is around that time in the semester where licenses are expiring. Since this isn't the first time I've had this issue, I have provided the following documentation on how to extend the license.

## Resetting the ESXi Trial License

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