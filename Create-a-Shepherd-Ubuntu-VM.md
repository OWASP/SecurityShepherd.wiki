1. Make a Ubuntu Server VM with default settings (Avoid LVM)
1. Ensure the VM has a NAT Network Adapter (For Internets) and an Host-Only/Bridged adapter (For SSHing)
1. Install OpenSSH and then ssh in with Putty so you don't have to deal with a VM Console

> apt-get install -y openssh-server

1. Run the following;

> sudo apt-get update -y  
> sudo apt-get install -y python-software-properties  
> sudo add-apt-repository -y ppa:webupd8team/java  
> sudo apt-get update -y  
> sudo apt-get install -y oracle-java7-installer  
> sudo apt-get install -y tomcat7 tomcat7-admin mysql-server-5.5 