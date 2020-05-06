**Workspace Setup** 

Pre-requites
Software 
Java 1.8.0_251
apache-ant-1.9.14-bin
apache-tomcat-9.0.34
Eclipse  (GIT and GWT plugin)
GWT 2.8.0
1.	Connect to GIT repository and import the workspace 

**Binaries Setup**

Pre-requites 
Software 
Java 1.8.0_251
apache-ant-1.9.14-bin
apache-tomcat-9.0.34
MySQL Database 

Setup instruction
1.	After downloading code from GIT repository got to Library directory 
2.	Update following files with appropriate values
a.	Setenv.bat
b.	Build.xml
c.	Hibernate.cfg.xml
3.	Execute the \MTCommandInitializeDatabase.bat. This is will create some of the system tables in the data base 
4.	Execute following scripts to create remaining tables
CreateBatchTable_MYSQL
QuartzJobsTableCreation
5.	User scripts in the Settings folder to creates initial data setup operation 

**Jobs Setup**
 
Pre-requites 

Java 1.8.0_251
apache-tomcat-9.0.34
MySQL Database 

Setup instruction
1.	Download the WAR file and deploy it on the tomcat
2.	Copy the RunTimeLibraries into the tomcat\shared directory 
3.	Update Catalina.properties . Add the list of libraries based on the phases that needed to be used 
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Common/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Hibernate/conf/","${catalina.home}/shared/RunTimeLibraries/Hibernate/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Project/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Quartz/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Quartz/conf/",
4.	Update the Hibernate.cfg.xml with database details 


**Managetransfer setup **

Pre-requites 
 
Java 1.8.0_251
apache-tomcat-9.0.34
MySQL Database 

Setup instruction
1.	Download the WAR file and deploy it on the tomcat
2.	Copy the RunTimeLibraries into the tomcat\shared directory 
3.	Update Catalina.properties 
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Common/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Hibernate/conf/","${catalina.home}/shared/RunTimeLibraries/Hibernate/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Project/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Quartz/lib/*.jar","${catalina.home}/shared/RunTimeLibraries/Quartz/conf/",
4.	Update the Hibernate.cfg.xml with database details 



