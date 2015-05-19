- Install Ubuntu Server on your hardware or VM (Avoid LVM for VMs)
- If you're setting up a VM, Ensure the VM has a NAT Network Adapter (For Internets) and an Host-Only/Bridged adapter (For SSHing). You may need to update the interfaces file to have both adapters utilised by the OS
- If you're setting up a VM, Install OpenSSH and then ssh in with Putty so you don't have to deal with a VM Console
```{r, engine='bash', count_lines}
apt-get install -y openssh-server
```

- Run the following (Use "CowSaysMoo" for MySqlRoot pass to manual config steps);  

```{r, engine='bash', count_lines}
sudo apt-get update -y
sudo apt-get install -y python-software-properties 
sudo add-apt-repository -y ppa:webupd8team/java  
sudo apt-get update -y  
sudo apt-get install -y oracle-java7-installer  
sudo apt-get install -y tomcat7 tomcat7-admin mysql-server-5.5
```


- Transfer the ROOT.war and SQL files from a Shepherd Manual Pack Download to the VM's ~ directory via Filezilla or some sFTP application
- Run the following  

```{r, engine='bash', count_lines}
sudo apt-get install -y dos2unix  
sudo dos2unix *.sql  
sudo chmod 775 *.war  
cd /var/lib/tomcat7/webapps/  
sudo rm -rf *  
sudo mv -v ~/ROOT.war ./  
cd ~  
echo "MySql Password...:"  
mysql -u root -e "source coreSchema.sql" --force -p  
echo "MySql Password..."  
mysql -u root -e "source moduleSchemas.sql" --force -p  
sudo -i  
echo "JAVA_HOME=/usr/lib/jvm/java-7-oracle" >> /etc/default/tomcat7  
echo "AUTHBIND=yes" >> /etc/default/tomcat7
```

If you want to run tomcat on port 80, you'll need to update the /var/lib/tomcat7/conf/server.xml file manually. Change the listener port to the following:

```{r, engine='xml'}
<Connector address="0.0.0.0" port="80" protocol="HTTP/1.1" connectionTimeout="20000" URIEncoding="UTF-8" />
```   

- Then you'll need to run these commands to make Tomcat work on port 80

```{r, engine='bash', count_lines}
sudo -i  
touch /etc/authbind/byport/80  
chmod 500 /etc/authbind/byport/80  
chown tomcat7 /etc/authbind/byport/80
```
- Done
