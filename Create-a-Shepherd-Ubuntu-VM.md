1. Make a Ubuntu Server VM with default settings (Avoid LVM)
1. Ensure the VM has a NAT Network Adapter (For Internets) and an Host-Only/Bridged adapter (For SSHing). You may need to update the interfaces file to have both adapters utilised by the OS
1. Install OpenSSH and then ssh in with Putty so you don't have to deal with a VM Console

> apt-get install -y openssh-server

1. Run the following (Use "CowSaysMoo" for MySqlRoot pass);

> sudo apt-get update -y  
> sudo apt-get install -y python-software-properties  
> sudo add-apt-repository -y ppa:webupd8team/java  
> sudo apt-get update -y  
> sudo apt-get install -y oracle-java7-installer  
> sudo apt-get install -y tomcat7 tomcat7-admin mysql-server-5.5 

1. Transfer the ROOT.war and SQL files from a Shepherd Manual Pack Download to the VM's ~ directory via Filezilla or some sFTP application
1. Run the following

> sudo apt-get install -y dos2unix  
> sudo dos2unix *.sql  
> sudo chmod 775 *.war  
> cd /var/lib/tomcat7/webapps/  
> sudo rm -rf *  
> sudo mv -v ~/ROOT.war ./ 
> echo "MySql Password...:   
> mysql -u root -e "source newCore.sql" --force -p  
> echo "MySql Password..."  
> mysql -u root -e "source exposedSchema.sql" --force -p  

