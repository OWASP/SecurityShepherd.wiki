> [!IMPORTANT]
> **This wiki is being retired.** The Security Shepherd documentation has moved to **https://owasp.github.io/SecurityShepherd/**. This page describes older versions of Security Shepherd, and will be replaced by a link to the new site once 4.0 is released.

# Before Setting up Shepherd

You need to have the following things installed and setup locally before Setting up Shepherd;
1. [Tomcat Server 8.5](https://tomcat.apache.org/download-80.cgi) (Recommended to [configure SSL](https://tomcat.apache.org/tomcat-8.0-doc/ssl-howto.html) connections as well)
2. MariaDb Server 10.6 (Create an admin shepherd user as well)

# The Shepherd Setup

1. Download the [Shepherd Manual Pack](https://github.com/OWASP/SecurityShepherd/releases)
2. Extract the zip
2. Put the ROOT.war in your tomcat server's webapp directory
2. Ensure the tomcat user can write files to $CATALINA_HOME/conf (Used for DB Setup Wizard)
3. Restart Tomcat
4. Open your Tomcat Server in your browser (Default Insecure Tomcat Running Locally: http://127.0.0.1:8080)
5. You will be brought to the Shepherd Setup Wizard. Enter your Database and Database User details here
6. Ensure you have selected the "Fresh Database" override option and click submit
7. Sign in with the default admin / password credentials **and then update the password in the following prompt**.
8. You're Done!