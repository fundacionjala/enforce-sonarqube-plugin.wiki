# Enforce Sonarqube Plugin
## Description

The plug-in enables analysis of Apex source code with SonarQube.

## Steps to Analyze a Apex Project

> Note: It's recommended to compile apex plug-in from a **stable release** or the **develop** branch

1. Install SonarQube Server 
   * [Download](http://www.sonarqube.org/downloads/) and unzip the SonarQube distribution (let's say in "C:\sonarqube" for windows or "/etc/sonarqube/" for linux)
  
2. Install [SonarQube scanner](https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-2.6.1.zip) and configure sonar-runner as an enviroment variable
   * For linux use go to /etc/profile file, and add at the end of the file this code 

               export SONAR_RUNNER_HOME=.../sonar-scanner-2.5.1
               export PATH=$PATH:$SONAR_RUNNER_HOME/bin.

   * For windows use [these](http://www.computerhope.com/issues/ch000549.htm) steps using sonar scanner path and its bin folder as well.

3. Install Apex Plug-in: to do this copy and paste plugin apex-plugin.jar [from here](https://bintray.com/fundacionjala/enforce/enforce-sonar-plugin/view) into "../sonarqube/extensions/plugins".
   
 * Start the SonarQube server:

        ![starting SonarQube server](https://github.com/fundacionjala/enforce-sonarqube-plugin/blob/gh-pages/img/starting-sonarQube.png)

3.1 Log in as administrator: generally initial credentials are admin admin, once there go to Rules select Apex in the left panel, then look for an option called Bulk Change 

4. Create a sonar-project.properties file at the root of your project

           sonar.projectKey=my:project
           sonar.projectName=My project
           sonar.projectVersion=1.0
           sonar.language=apex
           sonar.sources=classes
           sonar.modules=src

      > **sonar.projectKey**: must be unique in a given SonarQube instance

      > **sonar.projectName**: this is the name displayed in the SonarQube UI

      > **sonar.language**: specifies the language for analysis

      > **sonar.sources**: the name of the folder that contains apex classes it is called often "classes".

      > **sonar.modules**: modules is for sources main module "src"

5. Run sonar-runner command from the project root dir.

6. Follow the link provided at the end of the analysis to browse your project's quality in SonarQube UI (see: [Browsing SonarQube](http://docs.sonarqube.org/display/SONAR/Browsing+SonarQube)).

---
# Enforce plug-in for developers.

## Prerequisites
To build a SonarQube plug-in, you need [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 8 (or greater) and [Maven](http://maven.apache.org/download.cgi) 3.1 (or greater). 

## Structure
Enforce plug-in divides its structure in the following modules:
```
enforce-sonarqube-plugin
  | - apex-checks
  | - apex-squid
  | - sonar-apex-plugin
  /
```
***[apex-checks](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Apex-Checks):*** Represents all sonarqube rules for analyze Apex language.

***[apex-squid](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Apex-Squid):*** Represents to static source analyzer, which provides an AST.

***[sonar-apex-plugin](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Sonar-Apex-Plugin):*** Represents to implementation of sonarqube plugin for Apex language.