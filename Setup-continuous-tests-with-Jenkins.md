# What is Jenkins
Jenkins is a CI (contiuous integration) and CD (continuous delivery) software that builds software in a concise repeatable way.

## Allure plugin for Jenkins
The Allure project has created a plugin for Jenkins that simplifies the report handling and enables the trend history generation for the reccent builds.
[[images/allure_jenkins.png|alt=Allure Jenkins Plugin]]

In order to use that plugin you need to install it first. Log into Jenkins as an administator and navigate to the "Manage Plugins" page.
[[images/jenkins_plugin_management.png]]
Click then the "Available" tab, search for the "Allure Jenkins Plugin" and install it. Do the same for the "Xvfb plugin" if you want to run browser based tests on the machine that also hosts Jenkins.
[[images/jenkins_available_plugins.png]]

After that you need to configure the new installed plugin(s).
**NOTE**: Since Xvfb is system specific we can not provide 	 

[[images/jenkins_global_config_allure.png]]

 by following these [[instructions|https://docs.qameta.io/allure/#_jenkins]].



After that you can add a post build action that will create the report. The plugin will access former builds in order to acquire the data that is necessary to create a trending graph like in the screenshot above.

## Web driver tests
In order to get web driver based tests running with Jenkins, the build system needs either a web driver and framebuffer setup in order to render a browser or your browser configuration needs to refer a [[Selnium grid|https://github.com/Xceptance/neodymium-library/wiki/Selenium-grid]].

### Local web driver
Jenkins can execute web driver based tests in its own 
A local web driver can used
First a web driver and  
[[https://github.com/Xceptance/neodymium-library/wiki/How-to-set-up-a-WebDriver]]

### Remote web driver
[[Selnium grid|https://github.com/Xceptance/neodymium-library/wiki/Selenium-grid]]
