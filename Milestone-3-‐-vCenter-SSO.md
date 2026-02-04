This is a continuation milestone 3 where we will finish updating vSphere and configuring our SSO provider.

### Updating vCenter

1. In your xubuntu box, visit vcenter.seraphim.local:5480. The port is important to get to the management interface. Sign in with your root account.

<img width="441" height="467" alt="{2B7961E8-F7A5-4CA4-84E9-1F76E8BA4646}" src="https://github.com/user-attachments/assets/182e18c7-92ea-463e-b678-75af51fa42b5" />

2. Navigate to Update and ensure that you have no updates to install. The lab specifies you may need to update your version.

**Deliverable 1.  Provide Screenshots that show:**
_Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)_

<img width="780" height="341" alt="{ED52BC3A-6268-40FD-997F-690D6CCFD8F5}" src="https://github.com/user-attachments/assets/9602714a-faf0-46ec-80bf-ca1a2558e5f8" />

### SSO Integration

1. Your vCenter box should be connected to the proper NTP server. On your DC01 box, log in and open an elevated command prompt. Enter the command *w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /update* and *w32tm /resync*.

<img width="848" height="91" alt="{0F58CAAA-8A5A-4B42-9149-B7F78828D931}" src="https://github.com/user-attachments/assets/e9bd629e-30c5-405f-b4f9-995223ebfedd" />

2. 