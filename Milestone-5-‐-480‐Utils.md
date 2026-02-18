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

4. Now that Git is configured, we can install VSCode. In your xubuntu terminal, enter *pwsh* and enter the following command:

> sudo snap install code --classic

### PowerCLI and Modules

1. Still in Powershell on xubuntu, ensure you are in your Tech Journal directory. Next, run the following commands:

> mkdir modules

> cd ./modules/

> mkdir 480-utils

> cd ./480-utils/

> New-ModuleManifest -Path .\480-utils.psd1 -Author "seraphimgerber" -RootModule '480-utils.psm1' 

> touch 480-utils.psm1

> exit

> git add .

> git commit -m "new stuff yay!"

> git push

2. Once you've exited Powershell and are still in your Tech Journal directory, run *code .* to open VSCode in your directory.

<img width="419" height="70" alt="image" src="https://github.com/user-attachments/assets/b6a3e201-024e-45ef-a5c3-4bcdc19af33c" />

3. In 480-utils.psm1, create your first function, which will be a banner, using the script:

```
function 480Banner()
{
    Write-Host "Hello 480!"
}
```

4. Hit Ctrl + S to save the file, then open the terminal using View > Terminal.

<img width="298" height="326" alt="image" src="https://github.com/user-attachments/assets/63587693-1a83-44c5-94c0-06446fe8c2c1" />

5. In the terminal, enter *pwd* and copy your current directory. Next, enter *code $profile* and type the following line:

> $env:PsModulePath = $env:PsModulePath + ":/home/xubuntu/SEC-480-Advanced-Topics-in-Cyber-Security/modules"

6. Hit another Ctrl + S to save the file. Close and reopen VsCode, then in the terminal, run *$env:PSModulePath.*

<img width="318" height="91" alt="image" src="https://github.com/user-attachments/assets/46e36c02-53c0-4edf-b157-bb581e45b624" />

7. Enter the command *Import-Module "/home/xubuntu/SEC-480-Advanced-Topics-in-Cyber-Security/modules/480-utils" -Force*. Now, running the module *480banner* works!

<img width="317" height="72" alt="image" src="https://github.com/user-attachments/assets/848d7dea-0d2c-4381-9ffb-f8712c907b0f" />

8. Run *Install-Module -name VMware.PowerCLI -Scope CurrentUser* to install PowerCLI.

9. Back in the 480-utils.psm1, enter the following script:

```
function 480Connect([string] $server)
{
    $conn = $global:DefaultVIServer
    #checking if we are already connected
    if ($conn){
        $msg = "Already connected to: {0}" -f $conn

        Write-Host -ForegroundColor Green $msg
    }else {
        $conn = Connect-VIServer -Server $server
        #if check fails, Connect-VIServer handles exception
    }
}
```

10. Run another *Import-Module "/home/xubuntu/SEC-480-Advanced-Topics-in-Cyber-Security/modules/480-utils" -Force*, then ensure that *480Connect -server "vcenter.seraphim.local"* works. To avoid errors, I logged in using seraphim-adm@seraphim.local.

<img width="317" height="115" alt="image" src="https://github.com/user-attachments/assets/d9f6d6e4-52ff-4b71-80b9-109e237a4618" />
