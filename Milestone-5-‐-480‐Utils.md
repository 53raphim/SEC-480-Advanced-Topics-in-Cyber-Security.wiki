In a previous milestone, we installed powershell and powercli and accessed vsphere both interactively through commands such as Get-VM as well as through a .ps1 script of your own making.  In this module we will make a powershell module that we will build upon over the course of the semester.

### Installing Git and VSCode on Xubuntu

1. Enter your xubuntu box and run a quick *sudo apt update*. Then, run *sudo apt install git*.

<img width="348" height="105" alt="image" src="https://github.com/user-attachments/assets/6d0f440c-6fa9-42f3-b522-70f99a70efec" />

2. Run the following lines for git configuration:

> git config --global user.name "seraphimgerber" # change this to your github username

> git config --global user.email "seraphim.gerber@mymail.champlain.edu" # change this to the email you use for github

> cd ~

> git clone https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security.git # change this to your github link and add .git at the end

> cd /SEC-480-Advanced-Topics-in-Cyber-Security # again, change to your name

> ssh-keygen -t ed25519 -C "seraphim.gerber@mymail.champlain.edu"

> cat ~/.ssh/id_ed25519.pub # do not forget the .pub

3. Once you've created the key, copy it. I used email to send it to myself from the xubuntu box so I could receive it and copy it on my computer. Once you've copied the key, in GitHub, click on your profile picture > Settings > SSH and GPG Keys > New SSH key and paste your output into the key box. Select Add SSH Key and you should be all set. Back in your xubuntu machine, run the following commands:

> git remote set-url origin git@github.com:seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security.git

> git add .

> git commit -m "message"

> git push
