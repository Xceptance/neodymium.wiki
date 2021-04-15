# What is Jenkins
Jenkins is a CI (continuous integration) and CD (continuous delivery) software that builds software in a concise repeatable way.

## Allure plugin for Jenkins
The Allure project has created a plugin for Jenkins that simplifies the report handling and enables the trend history generation for the recent builds.
[[images/allure_jenkins.png|alt=Allure Jenkins Plugin]]

In order to use that plugin you need to install it first. Log into Jenkins as an administrator and navigate to the "Manage Plugins" page.
[[images/jenkins_plugin_management.png]]

Click then the "Available" tab, search for the "Allure Jenkins Plugin" and install it. Do the same for the "Xvfb plugin" if you want to run browser based tests on the machine that also hosts Jenkins.

[[images/jenkins_available_plugins.png]]

After that you need to configure the new installed plugin(s).

**NOTE**: Since Xvfb is system specific we can not provide an installation guide for that.

[[images/jenkins_global_config_allure.png]]

 by following these [[instructions|https://docs.qameta.io/allure/#_jenkins]].



After that you can add a post build action that will create the report. The plugin will access former builds in order to acquire the data that is necessary to create a trending graph like in the screenshot above.

## Web driver tests
In order to get web driver based tests running with Jenkins, the build system needs either a (local) web driver and frame buffer setup in order to render a browser or your browser configuration needs to refer a [[Selenium grid|https://github.com/Xceptance/neodymium-library/wiki/Selenium-grid]].
In that case the browser itself runs on a different host and will be remote controlled with Selenium.

### Local web driver
Web driver based tests can be executed with Jenkins.
Jenkins can execute web driver based tests in its own. 
A local web driver can used
First a web driver and
[[https://github.com/Xceptance/neodymium-library/wiki/How-to-set-up-a-WebDriver]]

### Remote web driver
Selenium doesn't only work with local browsers it also is able to remote control a browser via web driver interface of the wire. In order to get that running read the
[[Selenium grid|https://github.com/Xceptance/neodymium-library/wiki/Selenium-grid]]

## Aborted Jenkins Jobs
When Jenkins Jobs are aborted, it sends a TERM signal so each process.
Unfortunately, Neodymium cannot properly kill remaining web drivers as well as open browsers.
This clean up has to be done manually.

If you have no parallel executions, you may use the following code to kill Firefox and Chrome instances as well as their corresponding web drivers:

```console
#!/bin/bash

function killWebDriversAndBrowser()
{
    # Kill Web Drivers
    ps --ppid=1 | awk '/(gecko|chrome)driver/ { print $1 }' | xargs kill -9

    # Kill Firefox
    pkill -9 -f -e firefox

    # Kill Chrome
    pkill -9 -f -e chrome
}

trap killWebDriversAndBrowser EXIT
```

Feel free to adapt the script to your web drivers as well as browsers.
