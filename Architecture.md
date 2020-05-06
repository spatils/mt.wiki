![](https://i.imgur.com/1qXwS3b.png)

Manage transfer utility can be deployed on either Windows/ UNIX based operating system. This utility can spread across multiple servers. Resources can be allocated to various components based on throughput requirement.
Here are main components of the architecture
 
**Manage Transfer Admin Utility** 
This is a front-end tool. It Is used to configure and monitor migration process. This component can be deployed on any compatible application server.

**Job Server**
Migration activities are executed on the JobServer. There can be multiple job servers. Multiple job servers can be deployed on the single server or multiple servers.  Job servers can be deployed on any compatible application server. 

**Binaries **
There is the group of the jars and configuration files used by Hibernate, Documentum, SharePoint , Quartz, Database processes 

**Development Workspace**
This is the source code of the entire product base 
