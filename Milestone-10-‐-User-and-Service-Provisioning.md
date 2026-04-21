### Users and Groups

1. Use AI to create a list of 100+ names and groups in a [CSV](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/tree/main/ansible).

2. We are going to reuse the [windows.yml](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/windows.yml) from the last lab in order to connect to dc-blue1.

3. Create an [ansible playbook](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/usergroups.yaml) that:
* creates a group for each unique group in the CSV file and places that group in the groups OU created in Milestone 9
* creates a domain User and assigns that user to the appropriate group with a random and secure password

I also made a [PowerShell script](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/users.ps1) to have the ansible script execute commands easily.

4. Run the playbook using the following command:

> ansible-playbook -i windows.yml usergroups.yaml

5. To verify, run the following commands:

> Get-ADUser -Identity "mercury" -Properties MemberOf, DistinguishedName | Select Name, DistinguishedName, MemberOf

> Get-ADUser -Identity "jupiter" -Properties MemberOf, DistinguishedName | Select Name, DistinguishedName, MemberOf

### File Services

1. Use 480-driver.ps1 to create a linked clone of Windows Server 2019.

<img width="689" height="317" alt="image" src="https://github.com/user-attachments/assets/8fe169a4-5b59-4588-89d7-2a1e64f05a3b" />

2. In the [windows.yml](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/windows.yml), add an entry for the fileserver. Ensure that you add the current DHCP IP it grabbed and note that you will need to change this after configuring the static IP.

<img width="351" height="140" alt="image" src="https://github.com/user-attachments/assets/cce1cec0-87e9-4e13-bb9f-5e94a52657fe" />

3. Create a [playbook](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/fileserver.yaml) for setting:
* a static IP address
* joining to domain
* creating a file share for each group from above and allow read/write permissions to the appropriate groups in Active Directory
* creating a Group Policy Such that members of each group have mapped drives that point to their groups file share

4. Run the playbook:

> ansible=playbook -i inventory.yml fileserver.yaml

### Windows Workstation

1. Upload a Windows ISO to your datastore.

<img width="1523" height="191" alt="image" src="https://github.com/user-attachments/assets/aaa66ce7-202c-4de3-b1ff-d497ad23200b" />

2. Create a VM and add the ISO.

<img width="788" height="238" alt="image" src="https://github.com/user-attachments/assets/0266f683-f381-459f-813b-193f961fbb81" />

3. Boot up the VM and install Windows.

<img width="668" height="482" alt="image" src="https://github.com/user-attachments/assets/a008c09d-fc9f-4934-82ec-8136736c2599" />

4. Install VMware Tools on the VM. Reboot when you're prompted.

<img width="540" height="134" alt="image" src="https://github.com/user-attachments/assets/99aff823-53d4-426b-aa27-4e2eb0ecb7dc" />

5. Take a base snapshot

<img width="481" height="350" alt="image" src="https://github.com/user-attachments/assets/7f94e70a-32a7-4cdb-ad1e-ca334bc80d78" />

6. Use 480-driver.ps1 to create a linked clone.

<img width="644" height="201" alt="image" src="https://github.com/user-attachments/assets/75b8abd6-5331-4f93-b41c-7e29fc30ea10" />

7. Add the new win-wks to the [windows.yml](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/windows.yml).

8. Create a new [playbook](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/workstation.yaml) for the workstation. Run the playbook:

> ansible-playbook -i windows.yml workstation.yaml
