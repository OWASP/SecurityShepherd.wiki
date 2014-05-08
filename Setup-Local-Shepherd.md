1. Make sure you have the git repositories for the SS downloaded
2. Install Tomcat
3. Install MySQL
4. Update SecurityShepherdCore/site/WEB-INF/site.properties to reflect your local DB settings **(DO NOT COMMIT THESE CHANGES)**
5. Update SecurityShepherdCore/site/WEB-INF/host.properties to reflect your local tomcat settings, eg: http://127.0.0.1:8080/ and http://127.0.0.1:8080/Exposed/ (They should end in slashes) **(DO NOT COMMIT THESE CHANGES)**
6. Update the tomcat property in SecurityShepherdCore/build.xml to be the Webapps directory of your Tomcat deployment **(DO NOT COMMIT THESE CHANGES)**
6. Update the tomcat property in SecurityShepherdExposed/build.xml to be the Webapps directory of your Tomcat deployment **(DO NOT COMMIT THESE CHANGES)**
7. Run the SecurityShepherdCore/database/masterSchema.sql in your MySQL server as a root user
8. Through eclipse run the build scripts
9. Navigate to http://127.0.0.1:8080/ to see Shepherd running
10. If you wish to deploy the Exposed Schema (The schemas/users for levels with SQL functionality) run the SecurityShepherdExposed/database/exposedSchema.sql in your MySQL server as a root user