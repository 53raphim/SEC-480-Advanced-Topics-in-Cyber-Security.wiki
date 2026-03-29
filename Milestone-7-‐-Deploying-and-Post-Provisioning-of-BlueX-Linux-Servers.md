In this module, we will be deploying 5 linux servers directly to a DHCP enabled BlueX LAN: (3 Rocky Linux and 2 Ubuntu).  Network configuration on FW-Blue1 will be adjusted similarly to the way we provision vyos. We will then adjust the networking configuration on 5 linux hosts.

### Create a Rocky 9.1 Base VM

1. Go to rockylinux.org and download the latest ISO. I've been having issues with 10.1, so I decided to go back a version and install the 9.7 Minimal ISO. 

<img width="1100" height="372" alt="{45783A33-F689-4DBB-A911-50DBEBA77E86}" src="https://github.com/user-attachments/assets/c24f6de4-7b31-4edd-8555-447adff02e51" />

2. Upload the ISO to your datastore2 ISO folder.

<img width="982" height="263" alt="{056E5037-169E-4D3D-9BE8-2D952CED1AE9}" src="https://github.com/user-attachments/assets/0cc5b1c6-a2ac-46fa-8c11-934706203ed0" />

3. Go through the steps of creating a new virtual machine using the Rocky ISO. Ensure that it is thin provisioned.

<img width="937" height="266" alt="{42E34CD0-D556-422A-BA35-D68170ECC692}" src="https://github.com/user-attachments/assets/804c236e-be69-4f6b-b927-a5258ac3d811" />

4. Power on the VM, install the OS off the ISO, then reboot

<img width="942" height="616" alt="{0660C62C-57DF-490A-B1B8-5C9FAFAE416A}" src="https://github.com/user-attachments/assets/82eed9c5-bc19-4ce6-9d12-f0c85d660798" />

5. Following the same steps we have for every other VM, remote the ISO and set it to use the host device after the reboot.

<img width="739" height="46" alt="image" src="https://github.com/user-attachments/assets/df1678bd-b4cc-44e3-8786-a83db10514e6" />

6. I put the box on 480WAN and set a static IP configuration.

7. I had to install *wget*. Next, I used the command *wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh*, then *chmod +x*'ed it and ran the script. 

8. Once the script is done running, reset the network settings to automatic, remove any IP configurations, then take a snapshot of the Rocky box called "Base".

### DHCP on fw-blue1 and a static route on 480-fw

1. In 480-fw, enter the following commands:

> configure

> set protocols static route 10.0.5.0/24 next-hop 10.0.17.200

> commit

> save

2. Next, create a new [inventory file](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/fw-blue.yaml) for fw-blue and a [playbook](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/dhcp-blue.yaml) for DHCP. 

3. Run the playbook using the following command:

> ansible-playbook -i fw-blue.yaml dhcp-blue.yaml

4. Next, use your PowerShell script to make 3 Rocky linked clones. Ensure that you are in PowerShell. 

<img width="614" height="422" alt="image" src="https://github.com/user-attachments/assets/407eb3d1-6eda-4feb-98e2-015fe92a12b9" />

5. Power each box on.

6. Run your "Get-IP" function for each box to ensure the DHCP server is working. It should have an IP on the 10.0.5.0 range. 

<img width="657" height="210" alt="image" src="https://github.com/user-attachments/assets/a2e69183-ae0d-474a-ac94-32636a5ccf8b" />

### Post Provisioning Rocky 1-3 with Ansible

1. In a regular bash shell in xubuntu-mgmt, create a keypair with the following command:

> ssh-keygen -t rsa -b 4096

2. Create a new [inventory file](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/new/main/ansible/rocky.yaml) for the 3 rocky boxes. Ensure that you are adding your own variables and information as needed.

3. Create a [playbook](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/tree/main/ansible/rocky-playbook.yaml) to suit the deliverables. 

4. Run the playbook using the following command:

> ansible-playbook -i rocky.yaml --ask-pass rocky-playbook.yaml -K

### Post Provisioning Ubuntu 1-2 with Ansible

1. Use your PowerShell script to make 2 Ubuntu linked clones.

<img width="660" height="155" alt="image" src="https://github.com/user-attachments/assets/cb3b3171-10ea-4a71-9df2-0139729126ac" />

2. Power on the boxes and use your "Get-IP" function to get the IP addresses for the inventory file.

<img width="658" height="149" alt="image" src="https://github.com/user-attachments/assets/20074f8d-8928-4e38-a499-2a3206471407" />

3. Copy the rocky.yaml into a new file called [ubuntu.yaml](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/ubuntu.yaml) and fill in the blanks with the proper information.

4. Do the same for the [ubuntu-playbook](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/ubuntu-playbook.yaml). Be mindful of indentation and syntax.

5. Run the playbook using the following command:

> ansible-playbook -i ubuntu.yaml --ask-pass ubuntu-playbook.yaml -K
