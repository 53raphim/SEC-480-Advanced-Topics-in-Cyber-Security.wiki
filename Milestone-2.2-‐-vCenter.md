Milestone 1 and 2 should be completed, we are going to augment our architecture further by deploying vCenter and adding our esxi host to it.

1. Upload the vCenter ISO to your datastore.

<img width="763" height="282" alt="image" src="https://github.com/user-attachments/assets/db1b25d5-47a8-40af-bc7c-abc7688ca989" />

2. On your xubuntu box, use command "sudo nano /etc/netplan/01-network-manager-all.yaml" to configure the network settings to use dc01 as DNS. Then run "sudo netplan apply".

<img width="526" height="282" alt="image" src="https://github.com/user-attachments/assets/b0f1ea2c-965b-4acf-8201-f5d9fd855432" />

3. Add your ESXi host to /etc/hosts

<img width="402" height="82" alt="image" src="https://github.com/user-attachments/assets/a651aa94-24f9-4f2c-91d1-0653cb703fe2" />

4. In the ESXi Host, go to Host > Manage > System > Time & Date > Edit NTP Settings, and add pool.ntp.org as the NTP server.

<img width="650" height="296" alt="image" src="https://github.com/user-attachments/assets/559f05b5-ae69-473a-a460-2e00263cc418" />

5. In the settings for the xubuntu box, add a new CD/DVD Drive and select the VCSA ISO that you uploaded earlier. It should mount automatically and open up in the VM.

<img width="649" height="33" alt="image" src="https://github.com/user-attachments/assets/84e65ad5-5570-4c4f-b657-eca01ca99050" />

<img width="630" height="499" alt="image" src="https://github.com/user-attachments/assets/d59488e5-eb0b-40fe-bea3-4334e46cea69" />

6. Hit a cd to ~ then a cd to /media/USERNAME/VMware VCSA/vcsa-ui-installer/lin64/. Run ./installer --no-sandbox and go through the graphical installer.

<img width="1006" height="760" alt="image" src="https://github.com/user-attachments/assets/48fe1524-9278-4afd-9eed-4f726857c03b" />

7. Click through the options, default for most. Refer to your super IP address for the ESXi host. I named the VM vcenter. Also make sure to select Thin Disk Mode.

<img width="938" height="488" alt="image" src="https://github.com/user-attachments/assets/7802154f-ecb1-4f85-a0c2-cfa73c583381" />

<img width="684" height="435" alt="image" src="https://github.com/user-attachments/assets/fecb92d6-7d7d-4856-8fb6-823faf9ee0a1" />

<img width="619" height="599" alt="image" src="https://github.com/user-attachments/assets/a3560ebe-ca6f-42ea-9154-25a892aea25c" />

