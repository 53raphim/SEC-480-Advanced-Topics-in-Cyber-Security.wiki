This is a continuation milestone 3 where we will finish updating vSphere and configuring our SSO provider.

### SSO Integration

1. Your vCenter box should be connected to the proper NTP server. On your DC01 box, log in and open an elevated command prompt. Enter the command *w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /update* and *w32tm /resync*.

<img width="848" height="91" alt="{0F58CAAA-8A5A-4B42-9149-B7F78828D931}" src="https://github.com/user-attachments/assets/e9bd629e-30c5-405f-b4f9-995223ebfedd" />

2. Back in vCenter, navigate to Administration > Single Sign On > Configuration. 

<img width="209" height="277" alt="{ABCA3099-67EF-4E79-AD96-FCA277446DD2}" src="https://github.com/user-attachments/assets/96bd143c-d97f-4f7c-a2fc-445599c16b8b" />

3. Navigate to Active Directory Domain and select Join AD. Enter seraphim.local and enter the administrator username for your domain. Note that the username should be administrator@seraphim.local, not root.

<img width="465" height="305" alt="{70AF6668-8BFA-4BEA-98C4-3CB11EF80E30}" src="https://github.com/user-attachments/assets/d357f178-a372-4702-937d-96707ed97743" />

4. Restart your vcenter box. It will take a good 10 minutes for the services to start back up.

5. Navigate back to Administration > Single Sign On > Configuration. In the Identity Sources tab, select Add, and add the SERAPHIM.LOCAL domain.

<img width="644" height="326" alt="{60B8EC78-B1FB-4C23-8A23-50FE949D12B7}" src="https://github.com/user-attachments/assets/cb9ce627-d9d4-444d-9584-480cb1b0dcd0" />

6. 