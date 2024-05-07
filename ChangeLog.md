##Version 5.0

- Feature: Browser preferences set in global configuration: Chrome & FF
- Feature: Support jUnit5: ??

- Update: Snakeyaml 2.0 : Unsafe deserialization vulnerability in SnakeYaml (CVE-2022-1471)
- Update: Selenium 4/Selenide 7

- Improvement: @WIP- Annotation: Makes it possible to run a single test
- Improvement: Timing settings in long-format: common standard 
- improvement: Configure standard download folder
- Improvement: Filter test Execution: use regex for class name, method name and data set id to filter testcase execution
- Improvement: Locale Check: checks for given locale matching a given list

- Deprecated: Opera and PhantomJS driver no longer supported: removed due to Selenium 4 update, which no longer supports these driver


##Version 4.1.5

As the previous Snakeyaml version (1.31) has some vulnerabilities that were fixed with the 1.33 version, we updated the dependency to make the library more secure.

Updates:
- Snakeyaml 1.33

##Version 4.1.4

After Apache Common Text released a new version (1.10.0), we decided to update the dependency to prevent any attack scenarios from that side. We also updated some other tools to stay up-to-date.

Updates:
- Apache Commons Text 1.10.0
- Apache Log4j dependencies 2.17.1
- Apache Commons Lang 3.12.0
- Snakeyaml 1.31

##Version 4.1.2

After Log4j released a new version (2.16.0), we decided to update the dependency to prevent any attack scenarios from that side. We also updated some other tools to stay up-to-date.

Updates:
- Apache Log4j dependencies 2.16.0
- Apache Commons CSV 1.9.0
- Apache Commons Lang 3.12.0
- Browserup 2.1.2
- Jayway Jsonpath 2.6.0
- JUnit 4.13.2
- Slf4j API 1.7.32
- Snakeyaml 1.29

##Version 4.1.1

Security release
Even though the standard usage of Neodymium itself doesn't provide an easy/useful attack scenario for the log4j issue (https://nvd.nist.gov/vuln/detail/CVE-2021-44228), we would like to encourage all our users to update the Neodymium dependency as soon as possible to avoid any further risks.

Updates:
- Apache Log4j dependencies 2.15.0

##Version 4.1.0

Ingredients for this release: 2-3 cups of features, one spoon of bug fixes and a handful documentation :stew:

# Required Adoption
* Cucumber 6 no longer supports configuration via system property variables as stated in the [allure documentation](https://docs.qameta.io/allure/#_cucumber_jvm) see ([issue](https://github.com/cucumber/cucumber-jvm/pull/1958)). So if you use Neodymium with Cucumber as BDD approach, perform the following tasks to adapt these changes in your test suite:
  * Remove the following part from the `maven-surefire-plugin` plugin:
  ```
    <systemPropertyVariables>
      <cucumber.options>--plugin io.qameta.allure.cucumber5jvm.AllureCucumber5Jvm</cucumber.options>
    </systemPropertyVariables>
  ```
  * Option one within the test case:
  ```Java
    @CucumberOptions(
      features = "src/test/java/template/cucumber/features", glue = “template", 
      plugin = {“io.qameta.allure.cucumber6jvm.AllureCucumber6Jvm”}
    )
    public class RunAllFeaturesTest
    {
    }
  ```
  * Option two within the `src/test/resources/cucumber.properties` file:
  ```
    cucumber.plugin=io.qameta.allure.cucumber6jvm.AllureCucumber6Jvm
  ```

# Content
**Features:**
* Add check for test data key exists - #141 [documentation](https://github.com/Xceptance/neodymium-library/wiki/Utility-classes#datautils)
* Offer fixed random support - #85 [documentation](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-context#fixed-random-support)
* Print a one line Neodymium version information at runtime - #139 [documentation](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-context#version)
* Support global browser settings - #123 [documentation](https://github.com/Xceptance/neodymium-library/wiki/Multi-browser-support#global-browser-profile-configuration)

**Improvement, Documentation and Bugfixes:**
* Add How to Run Neodymium wiki page - #140 [documentation](https://github.com/Xceptance/neodymium-library/wiki/Basic-Setup-and-Run)
* Consolidate JavaDoc - #107 (ongoing)
* Document test execution order - #134  [documentation](https://github.com/Xceptance/neodymium-library/wiki/JUnit)
* Fix displaying of ignore reasons for test methods in allure report - #145 
* Improve SelenideAddons.wrapAssertionError - #142 
* Remove support for ftp proxy - #144 
* Stabilize the SelenideAddonsTest - #143

**Deprecated:**
* Deprecate SelenideAddons.matchAttribute - #146: 
  * Please switch to `com.codeborne.selenide.Condition.attributeMatching`. 
  * **Note:** You need to adapt your regex. You could add `.*` at the beginning and the end to match the current behavior (contains the given regex) or define it more precisely according to your test case.

**Updates:**
* Allure Report dependencies 2.13.6 - #138   
* Cucumber dependencies 6.8.1 - #138  
* JUnit 4.13.1 - #138 
* Selenide 5.15.1 - #138 
* Snake YAML 1.27 - #138 

##Version 4.0.0

:four_leaf_clover: ping, pinG, piNG, pING, PING - Major Release v4.0.0 :four_leaf_clover:

This time we added some new features for test executions, updated our dependencies, fixed some bugs and last but not least raised the JRE to 11.

# Required Adoption
* Make sure your execution environment provides Java 11 
* Update the Java version of your test project to 11 instead of 1.8 **edited**
* Update the aspectjweaver version to 1.9.6 to prevent issues with Java11 **edited**
* If you manipulated the `WebDriverCache` or accessed the current `WebDriver` you may need to adapt your code to the newest API.

# Content
**Features:**
* Added a basic method for drag and drop - #127 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Utility-classes#selenideaddons)
* Added a method to open a HTML snippet within the current browser #133 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Utility-classes#selenideaddons)
* Improved the embedded local proxy - #117 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-configuration-properties#Local-proxy-configuration-properties)
* Added the possibility to configure the maximal number of reuses for the WebDriver - #124 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/How-to-set-up-a-WebDriver#Configuring-the-max-reuse-setting)

**Improvement and Bugfixes:**
* Improved and fixed tests for Neodymium itself: #121, #125, #128, #132 
* Removed explicit Google Guava dependency - #131 
* Removed a bug that occurred while clearing the WebDriverCache when more than one Browser was used - #124  

**Updates:**
* JRE to 11 - #135 
* Allure Report dependencies 2.13.5 - #119   
* Apache Commons Lang 3.11 - #119 
* Apache Commons Text 1.9.0 - #119 
* Apache Log4j dependencies 2.13.3 - #119  
* BrowserUpProxy Core 2.1.1 - #119  
* BrowserUpProxy MITM 2.1.1 - #119  
* Cucumber dependencies 5.7.0 - #119  
* OWNER 1.0.12 - #119 
* Selenide 5.14.2 - #119 

##Version 3.6.0

Added some missing features and updated dependencies. :sparkles:

# Required Adoption
* Cucumber refactored its API once more and we decided to adapt it. So if you use Neodymium with Cucumber, you need to perform the switch to the newer version within your `DriverHooks` class since we only accept the new `Scenario` class. Use the following import: `import io.cucumber.java.Scenario`.
* Cucumber performed a major release so you also need to adapt you `pom.xml`. Replace the old adapter with the following line `<cucumber.options>--plugin io.qameta.allure.cucumber5jvm.AllureCucumber5Jvm</cucumber.options>`

# Content
**Features:**
* Add easy support for drag and drop e.g. sliders - #76 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Utility-classes#selenideaddons)
* Support ShadowDOM (Thanks to https://github.com/selenide/selenide for adding support) - #113 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Shadow-DOM-Testing)
* Add Method to get RemoteWebDriver - #115 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-context#WebDriver-and-browser)
* Integrated proxy to manipulate headers - #112 (Added basic support, more and documentation will follow with #117 )

**Updates:**
* Allure Report dependencies 2.13.2 - #114  
* Apache Maven Javadoc Plugin 3.2.0 - #106 
* Apache Commons CSV 1.8.0 - #114 
* Apache Commons Lang 3.10 - #114 
* Apache Log4j dependencies 2.13.0 - #114  
* Cucumber dependencies 5.6.0 - #114 
* Google Guava 28.2-jre - #114 
* Selenide 5.10.0 - #114 
* SnakeYAML 1.26 - #114 

##Version 3.5.0

Added some missing features and updated dependencies. :sparkles:

# Content
**Features:**
* Parse a specific path/key of the data set as custom object- #104 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Test-data-provider#complex-test-data-objects)
* Retry a whole chain after a StaleElementReferenceException occurs - #105 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Utility-classes#example-2)
* Added isSite function to Neodymium class - #108 - [documentation](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-context#site)

**Improvement:**
* DebugUtilsTest is flaky (fixed issue in Neodymium library test suite) - #102 

**Bugfixes:**
* Retry a whole chain after a StaleElementReferenceException occurs (fixed and documented the already available variant) - #105

**Updates:**
* Allure Report dependencies 2.13.1 - #106  
* Apache Commons Text 1.8.0 - #106 
* Apache Log4j dependencies 2.13.0 - #106  
* Apache Maven Compiler Plugin 3.8.1 - #106 
* Apache Maven Javadoc Plugin 3.1.1 - #106 
* Apache Maven Source Plugin 3.2.1 - #106
* Cucumber dependencies 4.8.0 - #106 
* Maven Surefire Plugin 22.2.2 - #106 
* Selenide 5.6.0 - #106 

##Version 3.4.0

##Version 3.3.1

##Version 3.3.0

##Version 3.2.0

##Version 3.1.0

##Version 3.0.0

##Version 2.1.0

##Version 2.0.0

##Version 1.1.0

##Version 1.0.0

Welcome to the v1.0.0 release of Neodymium-Library

We've spent a lot of work over the past month and we are happy to release a production ready version of Neodymium-Library today :tada:

A lot of work was used to refactor the code towards a seamlessly JUnit integration and testing. Also we used the time to overthink some of the features to increase their usability. Thus some things have changed and may need your attention in your ongoing Neodymium projects.

**General**

**New features:**
* Added `@SuppressBrowsers` and `@SuppressDataSets`: annotate a class or method with to prevent automatic test multiplication for that scope
* Extended [Multi-browser support](https://github.com/Xceptance/neodymium-library/wiki/Multi-browser-support) to support **headless** mode for Firefox and Chrome
* Extended DataUtils e.g. beside `int asInt(String key)` there is now a function which will return a given default if the key was not found `int asInt(String key, int defaultValue)`
* Eclipse JUnit view can now changed to display tests as a tree (default) or a flat list representation

**Changes:**
* `@Browser` annotation was changed to define only one browser at a time, but you can now use this annotation repeatedly. Thus you may need to change your existing code.

**Bugfixes:**
* Clear context: context wasn't cleared before test execution

**Updates:**
* no dependencies were updated

##Version 0.2.1

**General**
* Added support for Java10 build environments
* Increased unit test coverage

**Features:**
* Added visual assert basic support
* Added function parentsWithoutSubElement to SelenidePlus

**Updates:**
* Using Cucumber 2.4.0

##Version 0.1.0

**Features:**
* Added function parentsBySubElement to SelenidePlus
* Added basic auth support
* Extended Allure-Cucumber connector to support multiple example tables

**Bugfixes:**
* Localization file will now be read in UTF-8 encoding
* Context was not reset for every test in Cucumber execution
* Escaping issue for default configuration

**Updates:**
* Using Allure 2.6.0

##Version 0.0.9 (beta)

First release of Neodymium-Library.
------------------------
This software is currently not found in any central maven repository but in Xceptance's Nexus. To use this software add the following to your pom.

```xml
<repositories>
    <repository>
        <id>xc-nexus</id>
        <url>https://lab.xceptance.de/nexus/content/groups/public</url>
    </repository>
</repositories>
...
<dependency>
    <groupId>com.xceptance</groupId>
    <artifactId>neodymium-library</artifactId>
    <version>0.0.9</version>
</dependency>
```

##TODO copy all past release notes!
