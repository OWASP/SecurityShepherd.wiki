> [!IMPORTANT]
> **This wiki is being retired.** The Security Shepherd documentation has moved to **https://owasp.github.io/SecurityShepherd/**. This page describes older versions of Security Shepherd, and will be replaced by a link to the new site once 4.0 is released.

- Install Ubuntu Server on your hardware or VM (Avoid LVM for VMs)
- If you're setting up a VM, Ensure the VM has a NAT Network Adapter (For Internets) and an Host-Only/Bridged adapter (For SSHing). You may need to update the interfaces file to have both adapters utilised by the OS
- Run the following commands and follow the prompts (CowSaysMoo for Mysql password. If you want to use a non standard pass follow [this wiki instead](https://github.com/markdenihan/owaspSecurityShepherd/wiki/Setup-Ubuntu-Shepherd-Environment-(Manual)) )
```BASH
sudo wget https://raw.githubusercontent.com/OWASP/SecurityShepherd/master/SecurityShepherdCore/setupFiles/shepherdTotalInstall.sh -O shepherdTotalInstall.sh
sudo chmod 777 shepherdTotalInstall.sh
sudo bash shepherdTotalInstall.sh
sudo rm shepherdTotalInstall.sh
```
- Ubuntu is now running Shepherd over HTTPs on port 443 and port 80 redirecting to 443.