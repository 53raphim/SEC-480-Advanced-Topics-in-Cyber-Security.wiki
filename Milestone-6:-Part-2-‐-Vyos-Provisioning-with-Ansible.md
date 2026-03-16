This is a continuation of our exploration into Ansible. We’ll be exploring how to drop a vyos configuration with Ansible on a newly deployed VM. In the last lab we cloned your Vyos firewall into a new box for your  blue network. This box should still be untouched! We’re going to explore how to get it configured for your blue network purely with Ansible.

### Vyos Configurations

1. Power off blue10-fw and take a snapshot called "before-ansible".

<img width="477" height="348" alt="image" src="https://github.com/user-attachments/assets/9f5bb630-6a4c-4e9d-b422-4b468de9036a" />

2. 