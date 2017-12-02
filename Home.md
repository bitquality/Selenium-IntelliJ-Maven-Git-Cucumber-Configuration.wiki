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

2. Leave the default values or selection.

3. Open IntelliJ IDE -> File -> Settings -> Git -> make sure Git.exe is pointing to the installation folder of git. To validate Git installation click on Test button, if success then Git is integrated to IntelliJ successfully. If not uninstall Git , do a fresh installation and test again.


**Validate IntelliJ Proxy issue**:

1. Install Git from link: https://git-scm.com/download/win 

2. Open IntelliJ IDE -> File -> Settings -> Proxy -> Select AutoDetect Proxy Settings ,click on Check Connection button ,enter any website url e.g. http://www.bing.com and click Ok.
If you receive success message then your IntelliJ can connect to Internet for downloading maven libraries.


