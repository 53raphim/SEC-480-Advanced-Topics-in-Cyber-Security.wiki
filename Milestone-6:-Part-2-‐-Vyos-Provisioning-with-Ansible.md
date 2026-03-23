This is a continuation of our exploration into Ansible. We’ll be exploring how to drop a vyos configuration with Ansible on a newly deployed VM. In the last lab we cloned your Vyos firewall into a new box for your  blue network. This box should still be untouched! We’re going to explore how to get it configured for your blue network purely with Ansible.

### Vyos Configurations

1. I realized I set my blue10-fw incorrectly, so I had to reconfigure it to ensure it was on 480-WAN and BlueNet1, then had the proper IPs so I could use ansible on it:

> configure

> set interfaces ethernet eth2 address 10.0.17.34/24

> set interfaces ethernet eth3 address 10.0.5.2/24

> commit

> save

> exit

<img width="791" height="90" alt="image" src="https://github.com/user-attachments/assets/d9e9b157-4a4d-4951-8276-1f30e11d22a0" />

3. Power off blue10-fw and take a snapshot called "before-ansible".

<img width="477" height="348" alt="image" src="https://github.com/user-attachments/assets/9f5bb630-6a4c-4e9d-b422-4b468de9036a" />

4. Go into blue10-fw, enter *show configure*, and copy the text. In xubuntu-mgmt, under the ansible folder, make a new file called [config.boot.j2](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/config.boot.j2). Paste the output of *show configure*, except replace what you'd like to change with variables. 

5. Define the variables in an [ansible playbook](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/blob/main/ansible/vyos.yaml) for vyos provisioning.

6. Run using the *ansible-playbook* command.