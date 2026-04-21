### Users and Groups

1. Use AI to create a list of 100+ names and groups in a [CSV](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/tree/main/ansible).

2. We are going to reuse the [windows.yml](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/windows.yml) from the last lab in order to connect to dc-blue1.

3. Create an [ansible playbook](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/usergroups.yaml) that:
* creates a group for each unique group in the CSV file and places that group in the groups OU created in Milestone 9
* creates a domain User and assigns that user to the appropriate group with a random and secure password

I also made a [PowerShell script](https://github.com/53raphim/SEC-480-Advanced-Topics-in-Cyber-Security/new/main/ansible) to have the ansible script execute commands easily.

4. Run the playbook using the following command:

> ansible-playbook -i windows.yml usergroups.yaml

5. To verify, run the following commands:

> Get-ADUser -Identity "mercury" -Properties MemberOf, DistinguishedName | Select Name, DistinguishedName, MemberOf

> Get-ADUser -Identity "jupiter" -Properties MemberOf, DistinguishedName | Select Name, DistinguishedName, MemberOf

### File Services


### Windows Workstation