### Welcome to the Selenium-IntelliJ-Maven-Git-Cucumber-Configuration wiki!

**Maven Setup in Windows**:

1. Ensure JAVA_HOME environment variable is set and points to your JDK installation  e.g. C:\Program Files\Java\jdk1.7.0_51

2. Download maven setup from link: http://apache.forsale.plus/maven/maven-3/3.5.2/binaries/apache-maven-3.5.2-bin.zip 

3. Extract apache-maven-3.5.2-bin.zip in any directory and copy the path.e.g. C:\Program Files\Apache\apache-maven-3.5.2-bin

4. Update System Environment Variables to below.

    M2_HOME  : C:\Program Files\Apache\apache-maven-3.5.2-bin

    MAVEN_HOME :C:\Program Files\Apache\apache-maven-3.5.2-bin

5. Add or update PATH variable in the user variables with the value C:\Program Files\apache-maven-3.5.2\bin

6. Launch CommandPrompt or Terminal window and type "mvn".If the command is recognized then setup is successfull.


**Git Setup in Windows**:

1. Install Git from link: https://git-scm.com/download/win 

   Verify git installation:
   
   Open IntelliJ IDE -> File -> New -> Project From Version Control ->  Git -> enter git repository url as 
   https://github.com/Project-Quantum/Quantum-Starter-Kit  , enter directory name as any name you want and click clone.


2. Leave the default values or selection.

3. Open IntelliJ IDE -> File -> Settings -> Git -> make sure Git.exe is pointing to the installation folder of git. To validate Git installation click on Test button, if success then Git is integrated to IntelliJ successfully. If not uninstall Git , do a fresh installation and test again.


**Validate IntelliJ Proxy issue**:

1. Install Git from link: https://git-scm.com/download/win 

2. Try one of the below three options

Option 1:

Open IntelliJ IDE -> File -> Settings -> Proxy -> Select AutoDetect Proxy Settings ,click on Check Connection button ,enter any website url e.g. http://www.bing.com and click Ok.

If you receive success message then your IntelliJ can connect to Internet for downloading maven libraries.

Option 2 : 

please select "Automatic Proxy configuration URL"

Option 3 : 

please add below proxy information to settings.xml file in your m2 directory "C:\Users\<username>\.m2"


<?xml version="1.0" encoding="UTF-8"?>



<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

		  
<proxies>


    <!-- proxy
     | Specification for one proxy, to be used in connecting to the network.
     |
	  -->
    <proxy>


      <id>gatway</id>
      <active>true</active>
      <protocol>http</protocol>
	  <!--
      <username>proxyuser</username>
      <password>proxypass</password>
	    -->
      <host>hostname</host>
      <port>8000</port>
      <nonProxyHosts>>*.bns</nonProxyHosts>
    </proxy>
   
  </proxies>

<settings>


