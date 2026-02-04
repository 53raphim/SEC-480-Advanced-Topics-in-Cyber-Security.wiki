This is a continuation milestone 3 where we will finish updating vSphere and configuring our SSO provider.

### Updating vCenter

1. In your xubuntu box, visit vcenter.seraphim.local:5480. The port is important to get to the management interface. Sign in with your root account.

<img width="441" height="467" alt="{2B7961E8-F7A5-4CA4-84E9-1F76E8BA4646}" src="https://github.com/user-attachments/assets/182e18c7-92ea-463e-b678-75af51fa42b5" />

2. Navigate to Update and ensure that you have no updates to install. The lab specifies you may need to update your version.

**Deliverable 1.  Provide Screenshots that show:**
_Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)_

<img width="780" height="341" alt="{ED52BC3A-6268-40FD-997F-690D6CCFD8F5}" src="https://github.com/user-attachments/assets/9602714a-faf0-46ec-80bf-ca1a2558e5f8" />

3. Back in the vSphere client, log in and right-click the server, then select New Datacenter. Name the Datacenter SYS480.

<img width="253" height="169" alt="{2D5986FF-552A-4934-BD38-19434199B6B0}" src="https://github.com/user-attachments/assets/bfc88407-ae33-4004-bbb9-c285580793e4" />

4. Add your