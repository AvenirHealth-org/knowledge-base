---
title: Azure VMs
description: Discussing setting up a temporary VM for researcher use
---

It has been helpful in the past to setup a VM on Azure for researchers to use temporarily if they need to run some analysis which either will take too long on their local machine or use more memory than they have available.

One option for this, if they can containerise their analysis simply is to run it as a container instance or container app job. That works ok, but they won't be able to access the actual machine nor does it make getting files onto and off it easy. We'd need to create a file share and do an az copy of files over. Which if they are using source files from dropbox can be a bit fiddly. So I think sometimes best to give them a VM for some time.

To do this

1. Login to Azure and create an Ubuntu virtual machine
   1. Set a name and region for the VM
   2. Set the "Image", at time of writing I used Ubuntu Pro 24.04 LTS
   3. Set the architecture - it is probably best to use x64 unless you have a specific reason to use Arm.
   4. Set a size - probably sensible to pick a smallish machine for now, you can always increase it after
   5. Set auth to ssh public key, you can keep default username and let it generate a new key pair. The ssh key type doesn't matter too much. Set any name.
   6. Turn the "Public inbound ports" to None. We will set this later but restrict it by IP to avoid bot scanning.
   7. Go to "Disks" section and set any OS disk size your researcher might need.
   8. The rest of the settings you can probably keep as is. Click "Review and create" and create the VM
   9. It will prompt you to download an ssh private key - do this as we will use it to access the machine later
2. Go to the created resource and turn ssh acces on for specific IPs
   1. Go to the resource and select "Network settings" on the LHS.
   2. Click on RHS to "Create port rule" -> "Inbound port rule"
   3. Set the "Service" to ssh and it will set the destination port for you. Keep source port as "*"
   4. Change the "Source" dropdown to "IP Addresses" and in the "Source IP addresses" box add your own IP and optionally the IP for your researcher
   5. Set a name and click add
3. You can now ssh onto the VM
   1. Go to the "Connect" menu item for the "SSH command". Set the private key path to the file you downloaded earlier.
   2. You will probably need to modify the permissions on the ssh file to remove "group" and "other" access. I am not sure how this is different on windows, but you need to do this on linux. `chmod o-r ~/Downloads/<key-name>.pem` and `chmod g-rw ~/Downloads/<key-name>.pem`
   3. ssh onto the machine `ssh -i ~/Downloads/<key-name>.pem <vm-username>@<vm-ip>`
   4. You will be prompted to accept the fingerprint of the remote server and add it to known hosts. Go ahead and do that by typing `y`.
4. If your researcher is comfortable with bash then this is enough, they can ssh onto the machine the same way you have. If not, you need to ssh onto the machine and install a desktop environment and an RDP server. I'd recommend install xfce as it is very lightweight, but any desktop environment will do.
   1. Make sure package list is up to date `sudo apt update`
   2. Install xfce `sudo apt install xfce4 xfce4-goodies -y`
   3. Install xrdp `sudo apt install xrdp -y`
   4. Check the status of xrdp after installing `sudo systemctl status xrdp` you should see it is "active (running)" otherwise you might have to start the server.
   5. Set a password for the user for RDP access `sudo passwd <username>` this will then prompt you to enter a password twice
   6. Tell xrdp to start XFCE for the user
      ```
      echo xfce4-session > ~/.xsession
      sudo systemctl restart xrdp
      ```
   7. Ensure the crdp service can read its TLS key by adding the `crdp` user to the group that can read it.
      ```
      sudo adduser xrdp ssl-cert
      sudo systemctl restart xrdp
      ```
5. Allow RDP access in Azure
   1. Go to "Network settings" again and add a new inbound port rule in the same way we did for ssh
   2. Set the "Service" to "RDP" instead of "SSH"
   3. Set the "Source" to "IP Addresses" like we did for ssh and add the IP addresses that need to be able to access the server
   4. Set a name and click add
6. Install an RDP client on your and researchers machine. Pick your favourite, I am using remmina for linux.
7. Add the server to your RDP client
   1. Use the public IP shown in Azure on the "Connect tab". Not the "Local IP"
   2. Set the username and password to the user and pass you setup in the earlier step
   3. You might also want to set the resolution to "Use client resolution" but it will depend on your RDP client. Have a play around and pick what works for you.
   4. Click connect! And fingers crossed you should get a desktop environment after a few seconds.
8. If any problems there are a couple of things you might want to do
   1. Check the port is open from your local machine `nc -zv <vm-ip> 3389`
   2. On the server read the log `sudo journalctl -u xrdp -u xrdp-sesman -n 50` if there are any errors here that is probably a good place to start
