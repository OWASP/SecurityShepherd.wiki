> [!IMPORTANT]
> **This wiki is being retired.** The Security Shepherd documentation has moved to **https://owasp.github.io/SecurityShepherd/**. This page describes older versions of Security Shepherd, and will be replaced by a link to the new site once 4.0 is released.

# Upgrading Shepherd 2.3 to 2.4
You have a current instance of Security Shepherd V2.3, and you want to upgrade it to 2.4 without loosing any data? No Problem  
  
##Steps to Upgrade  
1. Download and run this SQL file on your DB server: [Upgrade Core Schema Script](https://github.com/OWASP/SecurityShepherd/raw/master/SecurityShepherdCore/setupFiles/updateCoreSchemaV2.4.sql)
2. Download and run this SQL file on your DB server: [Upgrade Module Schemas Script](https://github.com/OWASP/SecurityShepherd/raw/master/SecurityShepherdCore/setupFiles/updateModuleSchemasV2.4.sql)
3. Download the 2.4 Manual Pack, and replace your V2.3 war file with the new V2.4 war file.
4. Done