> [!IMPORTANT]
> **This wiki is being retired.** The Security Shepherd documentation has moved to **https://owasp.github.io/SecurityShepherd/**. This page describes older versions of Security Shepherd, and will be replaced by a link to the new site once 4.0 is released.

# Upgrading Shepherd 2.4 to 3.0
You have a current instance of Security Shepherd V2.4, and you want to upgrade it to 3.0 without loosing any data? No Problem  
  
##Steps to Upgrade  
1. Download and run this SQL file on your DB server: [Upgrade Core Schema Script](https://github.com/OWASP/SecurityShepherd/raw/master/SecurityShepherdCore/setupFiles/updateCoreSchemaV2.4toV3.sql)
2. Download the 2.4 Manual Pack, and replace your V2.4 war file with the new V3.0 war file.
3. Run the moduleSchemas.sql script from the manual pack on your Security Shepherd mysql instance
4. Install mongoDb and then run the mongoSchema.js file on that instance, using the default port for mongoDb
5. Done

All settings will be set to default after completing these steps and new levels will be marked as open.