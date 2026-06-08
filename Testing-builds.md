# Testing Linux in a Hyper-V Virtual Machine with VSCode

## Initial VM Setup
* Download latest Ubuntu 24.04 iso
* Quick Create a Virtual Machine, turn off secure boot, use the iso you downloaded above
* Note if you use a VPN you may need to do extra setup for DHCP to work
* Enable SSH server
  * Install SSH server: `sudo apt install openssh-server`
  * Enable at startup: `sudo systemctl enable --now ssh`
  * Create firewall rule: `sudo ufw allow ssh`
  * To later check the status of the SSH server use `systemctl status ssh.socket`
* Install git
  * `sudo apt install git`
  * Set your email (remember to use github email if you have one) `git config --global user.email "you@example.com"`
  * Set your name or github username `git config --global user.name "Your Name"`
* Set up a projects dir by running `mkdir ~/Projects`
* Shutdown and checkpoint the VM here

## Connect VSCode to VM
* Open VSCode
* Click the >< in the bottom left
* Click "Connect to Host"
* Click "Configure SSH Hosts..."
* Select your use ssh config file
* Set it up like this:
```
Host LinuxTesting # What it shows up as in VSCode
    HostName redwyre-Virtual-Machine.mshome.net # You can use a direct IP if you know what you are doing
    User redwyre
```
* Click on the >< again and run through the steps until you see "LinuxTesting" as a host
* Click on "LinuxTesting". This will open a new VSCode window, connect to the VM, and copy some files for VSCode

## Clone VRCX repo
* Select git tab on left, and select clone repo
* Select GitHub as source
* Type "vrcx-team/VRCX" for the main repo or "/VRCX" and select your fork
* Select `/user/yourname/Projects` as the destination
* Open the repo when asked



