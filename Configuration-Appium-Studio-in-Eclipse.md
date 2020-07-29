**Prerequisites**
Download and install Eclipse in version 4.7 (Oxygen) or greater.
Experitest cloud platform connection information includes URL, username, and password or Access Key.

**Installation process**
You can install Appium Studio for Eclipse in one of two ways:

[Install using Eclipse Marketplace](https://docs.experitest.com/display/TC/Appium+Studio+for+Eclipse+-+Installation#AppiumStudioforEclipseInstallation-InstallusingEclipseMarketplace)
[Install from file](https://docs.experitest.com/display/TC/Appium+Studio+for+Eclipse+-+Installation#AppiumStudioforEclipseInstallation-Installfromfile)

**Install using Eclipse Marketplace**
In your Eclipse IDE, go to Help → Eclipse Marketplace.
Type "Appium Studio" in the search field and click Go.

Click "Appium Studio for Eclipse" install and approve user agreement.
The eclipse will reboot before the plugin installation is complete.
Install from file

Download the Appium Studio for the eclipse from [here](https://experitest.com/mobile-test-automation/appium-studio-eclipse/).
In Eclipse go to the 'Help' menu and select 'Install New Software...' option.

**Note: Eclipse will reboot before the plugin installation is complete.**

**Appium Studio for Eclipse - First Configuration**

After installing Appium Studio for Eclipse the next step would be to connect it to a device cloud, if you have an onsite cloud you can use it. You can also use the Experitest Cloud Platform.

In order to work with a cloud, you will need the full cloud URL and an Access Key, to get an Access Key you will need your username and password.

To configure Appium Studio for Eclipse to use a cloud- click on the cloud icon (), or in the 'Appium Studio' menu select 'Cloud Configuration'.

If you do not have an access key to for Eclipse Cloud Platform, click on Get Access Key or navigate here to obtain one.

If  Get Access Key is clicked there will be a popup in which you must enter User Name and Password and click Connect.
With a successful connection, you will be able to choose a project from the list.  Please pick the project and click Get Key. 
Your key will appear in the access key field of the main window. Click OK to connect.

Connecting to a different cloud:

If you have a URL for a different cloud, click on the URL button and enter your URL

If you have an access key, Enter it in Access Key text box and click OK to connect.

Add 'Mobile' to view.
Click on 'Window' --> 'Perspective' --> 'Open perspective' --> 'Other'

Choose the 'Mobile'.

Once connected you should be able to view all the cloud devices in the Cloud Devices'view.

**Appium Studio for Eclipse - Project Configuration**

Appium Studio for Eclipse provides a simple way to configure your Java project.

Once applying the configuration/nature, to your project the following changes will take place:

Java classpath container will be added so that all of the needed jar files will be available.
BaseTest class will be generated. This class will provide some basic framework services to your test initialization.
AndroidDemoTest and IOSDemoTest will be generated which will contain boilerplate code for Android and iOS platforms respectively.
Gradle project's build.gradle and a Java properties file naming cloud.properties will be generated and added for simple integration into CI environments like Jenkins.

**To apply configuration do the following:**

Create a new Java project (or use an existing one).
Right-click on the Java project, select 'Configuration' then select 'Mobile Nature'.
Set the project nature of Mobile nature

In order to add Gradle nature to the project (this is optional), do the following:

Add Gradle nature, Add Gradle run configuration with tasks 'clean' and 'build'.
Click Run. This should build the project successfully. And Refresh the Project.

Reference link - [Test Development](https://docs.experitest.com/display/TC/Test+Development+Home)



