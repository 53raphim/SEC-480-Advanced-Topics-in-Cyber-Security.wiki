Milestone 1 and 2 should be completed, we are going to augment our architecture further by deploying vCenter and adding our esxi host to it.

1. Upload the vCenter ISO to your datastore.

<img width="763" height="282" alt="image" src="https://github.com/user-attachments/assets/db1b25d5-47a8-40af-bc7c-abc7688ca989" />

2. On your xubuntu box, use command "sudo nano /etc/netplan/01-network-manager-all.yaml" to configure the network settings to use dc01 as DNS. Then run "sudo netplan apply".

<img width="477" height="275" alt="image" src="https://github.com/user-attachments/assets/acef5a21-ec7b-416f-9d14-5c6506e3e3a8" />

3. Add your ESXi host to /etc/hosts

<img width="438" height="82" alt="image" src="https://github.com/user-attachments/assets/4482d62a-0e6e-477c-b730-16794215967e" />

4. 