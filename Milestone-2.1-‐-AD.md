Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

1. Upload a Win Server 2019 ISO to your datastore.

<img width="561" height="205" alt="{DF7DC141-051E-4FD7-84E8-30FE2C6F1EF4}" src="https://github.com/user-attachments/assets/6f09a24e-25a9-4be0-99dc-b5ea967a3817" />

2. Using the ISO you just installed, create a VM with 2 CPU cores, 4 GB RAM, 90 GB HDD, and a network adapter on the VM Network. Also ensure to thin provision the disk. Add the ISO as the CD / DVD Drive.

<img width="579" height="342" alt="{ECB45A66-EBB9-4494-9E54-E757F9C75A08}" src="https://github.com/user-attachments/assets/4cd0745c-af51-4a27-81e5-19729b3f0df7" />

3. Once the VM is created, enter the console. Boot through the ISO and install Windows Server 2019. Select "Custom" and choose the empty drive to install it onto.

<img width="528" height="293" alt="{B7C3AB6E-6A1B-42F7-9BB0-DAFF7A8AA82A}" src="https://github.com/user-attachments/assets/7f686cb0-31fc-4330-a5f7-b389ee677f67" />

4. 