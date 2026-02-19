> <span style="font-size: 25px; color:red"><strong>The Neodymium documentation has been relocated. You can now find the complete documentation <a href="https://docs.xceptance.com/neodymium/">here</a>, and the specific Release Notes page <a href="https://docs.xceptance.com/neodymium/release-notes/">here</a>.</strong></span>

## Version 5.3.0

"Ever tried. Ever failed. No matter. Try again. Fail again. Fail better."
_Samuel Beckett_

Neodymium 5.3.0 is mostly a bug-fix release with which we try again to eliminate bugs from our code, but we also add some new features to, well, try new things.

### Content
- Feature: [Retry Flaky Tests](Retry)
  - Flaky tests, caused by minor test or application issues, can be a major drain on productivity and undermine the general perception of the test reports. To stabilize such tests, we added the `@Retry` annotation, allowing the test automation to retry a specific test on specific error messages.
- TODO capabilities and video issue TODO
- Data Set Ranges: [some](link)
  - If you are handling a huge number of data sets but want to run your test just for a certain range, handling such test data can be quite difficult with only IDs or indices, so we introduced a range for these test cases. Just add `@DataSet((3,16))` to your test to run the test with data sets 3 to 16.
- fixed bug #335 - Fixed an issue with our URL filter on excluding certain paths.
- fixed bug #341 - When highlighting the viewport, we always blurred the non-viewport part, which could hide important error messages. This is now configurable.
- fixed bug #354 - Our Lighthouse audit assertions missed part of the list due to different JSON structures; this is now fixed.
- fixed bug #355 - Our Neodymium random seed was not reset after a test run, so it was only possible to rerun a full suite with the same seed instead of single tests. This is now possible.
- fixed bug #354 - The configuration value to take a screenshot on every step was not working in the last version but has been fixed.
- fixed bug #360 - We have different ways of retrieving test data, and not all of them ended up as an attachment in the report.
- fixed bug #363 - Running a test without a specific browser configuration used the Selenide WebDriver and broke a lot of features. Now, `@Browser` enables the default browser with videos and everything.
- fixed bug #364 - Our property substitution was not working correctly in the Allure environment section.
- fixed bug #369 - Our pop-up blocker did not work properly with SVG links. We have also done some optimization of the whole implementation.
- fixed bug #390 - Our test data view in the report showed issues with long values that were outside the JS number range. We added a workaround to handle this.
- fixed bug #393 - The `beforeEach` and `afterEach` methods in JUnit 5 caused some problems, which are now solved.
- fixed bug #383 - In our default browser, the Chrome password warning was sometimes interfering with site handling; we suppressed this by default.
- fixed bug #396 - Special circumstances like open alerts, broke the video recording.
- fixed bug #397 - There is a system property that can enable/disable browsers from a CI/CD pipeline. This did not work previously, but does now.
- fixed bug #357 - We had to remove some links to our old repository name.

## Version 5.2.0

"Perfection is no small thing, but it is made up of small things."
_Michelangelo_

This update is a smaller release, mostly focused on fixing bugs and implementing some under-the-hood improvements. It also includes a few enhancements to make the overall experience smoother, especially in CI/CD environments.

### Content
- Stabilized unit tests: Refactored the unit test code, fixed some flakyness and fixed unwanted cross test effects to improve stability.  
- Improvement: Support popup selectors with quotes: Added support for handling popup selectors containing quotes.  
- Improvement: Enable passing credentials for Browserstack via environmental variables, making it easier to use in CI/CD environments.  
- Improvement: Add possibility to mute Selenium logs: Added a feature to mute Selenium logs, which can be quite overwhelming and overshadow 
- fixed bug #322 - Fixed an issue where the browser was not started correctly for `@After` methods in tests if they were declared in a separate class.  
- fixed bug #319 - Fixed compatibility issues between Cucumber and Allure Cucumber JVM 
- fixed bug #346 - Fixed the audit evaluation logic for Lighthouse reports
- fixed bug #352 - A stacktrace was cluttering up the log files for each case which did not use any browser. Fixed it.

## Version 5.1.1 - Hotfix
"If you make a mistake and do not correct it, this is called a mistake."
_Confucius_

With our latest update a bug was introduced, which suppressed the browser in the after method in some cases. This is fixed with version 5.1.1

### Content
- Fixed: Browser handling bug that prevented proper execution of cleanup methods
- Added: New undiscovered features (also known as bugs) for future versions to tackle 😉



## Version 5.1.0

"Life is short and information endless: nobody has time for everything."
_Aldous Huxley_

This Neodymium update mostly centers about improving our [reporting](Reports) to give the results reviewer a better overview and a quicker way to identify issues, bugs or needed changes in the performed tests.

Also since accessibility and WCAG is a huge topic due to upcoming changes in international law, we now offer a simple way to include [Google Lighthouse Reports](https://developer.chrome.com/docs/lighthouse/overview?hl=de) into test automation.

### Content

#### WCAG Automation

- Feature: Create [Google Lighthouse Reports](Reports#lighthouse) directly from test automation runs

  - include Lighthouse Reporting as part of the normal user journey with a single method call
  - validate on lighthouse scores and specific audits

#### Reporting improvements

- Feature: [Improved Screenshots](Advanced%20Screenshots)
  - To better see what went wrong in a test cases we now use full page screenshots. Also, a highlighting of the viewport and the last used element can be enabled in the configuration.
- Feature: [Test Data Overview](Reports#add-test-data-to-report) on each Test Case
  - To have a better overview on which data was used we now add an overview in a JSON format to each test case
- Feature: [JSON Assertions](Reports#add-json-compare-to-report)
  - In cases where big chunks of JSON needs to validated giving a meaningful error message can be difficult, to tackle this, we added a simple way to add a JSON compare view between an expected and actual JSON to our reports
- Improvement: Enhanced [Environment Info](Reports#add-custom-data-to-environment-section-of-the-report). Allure offers an environment overview, which needs to be handled by altering a file. To utilize this feature better, Neodymium now offers two new features
  - Custom Values in environment info:
    - By setting properties, custom values can be added directly into the environment section of a report. In this way, reports with different test profiles or target systems can be easily differentiated.
    - The browsers used in a test run are now collected and also displayed in the environment section for a better overview
- Improvement: Current URL per Step
  - To more easily reproduce failed testcases manually a clickable link for each new URL is now displayed in the report.
- Improvement: Reduced displayed information for debug purposes
  - We removed some INFO sections from the default report, which can be reenabled for debug purposes


#### Other Changes

- Improvement: In-Page PopupBlocker
  - In cases where you face nondeterministic PopUps which affects your tests run, we added an automatic [PopUpBlocker](Popup-Blocker).
- Feature: [Seperate Sessions for Setup and Cleanup](Seperate-Browser-Sessions)
  - It is now possible to run the `@BeforeEach` and `@AfterEach` in separate, clean browser sessions.
- Improvement: Neodymium [properties](Neodymium-configuration-properties) can now be overwritten by system properties and environmental variables.
  - This allows pipeline runs to be configured independently of the state of the repository
- Improvement: [URL Validation](Neodymium-configuration-properties#url-properties)
  - To prevent a change of system due to misconfigured links on a test system, we can now add a validation on the main URL. If the test tries to open a link, which is not allowed, the test will fail instantly to prevent any harm which could be done by accessing the wrong system (e.g. placing orders or deleting data on a live website).
  - There is an exclude list and an include list. If the include list is set, only links which matches the given patterns will be allowed. If there's no include list set, any URL matching the patterns from the exclude list will result in a failed test.
- Improvement: [Support Passing Command Line Arguments](Multi-browser-support#browser-profile-configuration) To Driver
  - We now allow to commandline arguments (like reduce/increase webdriver logs, redirect them to separate file, change port etc.) to be passed via our configuration.

- fixed bug #305 - we improved the used mp4 codec of our recordings to cover more systems and more video players by default
- fixed bug #303 - video recording duration and frame rate is now closer to the expectations
- fixed bug #292 - selenium manager will only be downloaded if needed
- fixed bug #275 - fixed bug for concurrent file access when several JVMs access the environmental information file from allure

**Updates**

* Selenide to 7.6.0
* Surefire to 3.5.2
* Allure to 2.29.0
* Cucumber to 7.20.1
* log4j to 2.24.2
* JUnit to 4.13.2
* JUnit Jupiter to 5.11.3
* SnakeYaml to 2.3
* apache.commons-csv to 1.12.0
* apache.commons-text to 1.12.0
* apache.commons-lang3 to 3.17.0
* slf4j-api to 2.0.16
* commons-io to 2.18.0
* gson to 2.11.0


## Version 5.0.2 - Hotfix

"Change is the law of life. And those who look only to the past or present are certain to miss the future."
_John F. Kennedy_

Due to some changes in Chrome 127, some features of the libraries we use no longer work in the versions we had, so we had to jump on the update train and catch up to the latest version numbers.

**Updates**
* Selenide to 7.4.0
* BrowserUp Proxy to 2.2.17 (also changed dependency: now com.github.valfirst.browserup-proxy instead of com.browserup)
* Littleproxy to 2.0.22 

## Version 5.0.1 - Hotfix

"Any man can make mistakes, but only an idiot persists in his error."
_Marcus Tullius Cicero_

With our latest release we also introduced some minor bugs. Since one of those bugs allowed - in rare cases - test data to bleed over to another test case, we decided to release an bugfix release addressing our issues.

### Content

- fixed bug #266 - no more test data mixup between test cases
- fixed bug #263 - too much log data for catched StaleElementReferenceExceptions
- fixed bug #262 - slight unwanted change in browser config on inherited annotations
- fixed bug #182 - while removing old code we left some (now) unused config files, which might be confusing
- probably added some nice additional bugs to have more fun with the next release


## Version 5.0.0
The wait is over! Today we finally get back on the major release train and present you the new Neodymium 5.0.0. Back to state of the art technologies with Selenium 7 and JUnit 5 we bring a bunch of new functionalities, improvements and new features. 

Did you ever want to follow the whole journey of your automated user through the site? Well we now have a video recording of your testcases added. We improved the selection of tests to run as well as the way we can configure the browser and a lot of other smaller or bigger things to help you with your automation journey.

Please see below for what you can find inside the big box of updated code.

### Content

- Update: Selenium 4/Selenide 7

- Feature: Support JUnit5

  - see [here](JUnit#JUnit5) for changes compared to JUnit4

- Feature: Testrecording supported
	
  - saved as video or gif, for further information check the [documentation](testrecording)  

- Feature: [Browser preferences](Multi-browser-support#Browser-preference-configuration) can be configured via properties

  - Global browser settings like the home page, alerts permission, default folders, etc. can now be set in the properties files of the Neodymium browser properties using the keyword .preferences (Currently, these preferences are only supported by Chrome and Firefox.)

- Improvement: [Filter test execution](Neodymium-configuration-properties#Testfiltering-configuration)

  - Now it is possible to use regex for class name, method name and data set id to filter testcase execution

- Improvement: Configure standard [download folder](Multi-browser-support#Browser-profile-configuration)

  - Only for Chrome & Firefox

- Improvement: [Locale Check](Neodymium-context#Locale) 

  - checks for given locale matching a given list similar to Neodymium.isSite(String... sites)
  
- Improvement: [@WIP- Annotation](WorkInProgress)

  - You are able to run a single test, a nice way while implementing new stuff  

- Improvement: [@RandomDataSet annotation](Test-data-provider#Data-sets)

  - Allows to run tests with certain amount of random data sets, given from defined test data list
  
- Improvement: [@DataItem annotation](Test-data-provider#Data-item)  

  - Used to instantiate object with values stemming from test data

- Improvement: [Waiting functions](Utility-classes#Example5-optionalWaitConditions) optionalWaitUntilCondition & optionalWaitWhileCondition

  - Waits until an optional element matches a condition and returns false if the element does not match the given condition or cannot be found in given time.
  
- Improvement : Catching StaleElementReferenceException for SelenideAddons.$safe

- Improvement: Logging with Log4j as standard removed
  
  - If you want to use Logging, you can now integrate every library you want to use. For further Information look up how to setup [here](Logging)  

- Improvement: Timing settings in long-format

  - Because it is common standard

- Deprecated: Opera and PhantomJS driver no longer supported

  - removed due to Selenium 4 update, which no longer supports these driver
  
- Deprecated: Removed visual assertions

  - It never was perfect and we closed the beta version, working on a better solution
 
**Updates:**

- Allure 2.26.0
- Apache commons-csv 1.10.0
- Apache commons-lang3 3.14.0
- Apache commons-text 1.11.0
- Cucumber 6.9.0
- JUnit 4.13.1
- JUnit 5.8.0
- log4j 2.23.1
- Maven Compiler 17
- Selenide 7.2.0
- slf4j-api 2.0.12
- Snakeyaml 2.2
- Surefire 3.0.0.

### Required Adaption

Since this a big update with several major changes we created an article about the necessary steps to migrate to Neodymium version 5 [here](Migrate-to-Neodymium-5)

## Version 4.1.5

As the previous Snakeyaml version (1.31) has some vulnerabilities that were fixed with the 1.33 version, we updated the dependency to make the library more secure.

Updates:
- Snakeyaml 1.33

## Version 4.1.4

After Apache Common Text released a new version (1.10.0), we decided to update the dependency to prevent any attack scenarios from that side. We also updated some other tools to stay up-to-date.

Updates:
- Apache Commons Text 1.10.0
- Apache Log4j dependencies 2.17.1
- Apache Commons Lang 3.12.0
- Snakeyaml 1.31

## Version 4.1.2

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

## Version 4.1.1

Security release
Even though the standard usage of Neodymium itself doesn't provide an easy/useful attack scenario for the log4j issue (https://nvd.nist.gov/vuln/detail/CVE-2021-44228), we would like to encourage all our users to update the Neodymium dependency as soon as possible to avoid any further risks.

Updates:
- Apache Log4j dependencies 2.15.0

## Version 4.1.0

Ingredients for this release: 2-3 cups of features, one spoon of bug fixes and a handful documentation :stew:

### Required Adaption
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

### Content
**Features:**
* Add check for test data key exists - #141 [documentation](https://github.com/Xceptance/neodymium/wiki/Utility-classes#datautils)
* Offer fixed random support - #85 [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-context#fixed-random-support)
* Print a one line Neodymium version information at runtime - #139 [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-context#version)
* Support global browser settings - #123 [documentation](https://github.com/Xceptance/neodymium/wiki/Multi-browser-support#global-browser-profile-configuration)

**Improvement, Documentation and Bugfixes:**
* Add How to Run Neodymium wiki page - #140 [documentation](https://github.com/Xceptance/neodymium/wiki/Basic-Setup-and-Run)
* Consolidate JavaDoc - #107 (ongoing)
* Document test execution order - #134  [documentation](https://github.com/Xceptance/neodymium/wiki/JUnit)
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

## Version 4.0.0

:four_leaf_clover: ping, pinG, piNG, pING, PING - Major Release v4.0.0 :four_leaf_clover:

This time we added some new features for test executions, updated our dependencies, fixed some bugs and last but not least raised the JRE to 11.

### Required Adaption
* Make sure your execution environment provides Java 11
* Update the Java version of your test project to 11 instead of 1.8 **edited**
* Update the aspectjweaver version to 1.9.6 to prevent issues with Java11 **edited**
* If you manipulated the `WebDriverCache` or accessed the current `WebDriver` you may need to adapt your code to the newest API.

### Content
**Features:**
* Added a basic method for drag and drop - #127 - [documentation](https://github.com/Xceptance/neodymium/wiki/Utility-classes#selenideaddons)
* Added a method to open a HTML snippet within the current browser #133 - [documentation](https://github.com/Xceptance/neodymium/wiki/Utility-classes#selenideaddons)
* Improved the embedded local proxy - #117 - [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-configuration-properties#Local-proxy-configuration-properties)
* Added the possibility to configure the maximal number of reuses for the WebDriver - #124 - [documentation](https://github.com/Xceptance/neodymium/wiki/How-to-set-up-a-WebDriver#Configuring-the-max-reuse-setting)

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

## Version 3.6.0

Added some missing features and updated dependencies. :sparkles:

### Required Adaption
* Cucumber refactored its API once more and we decided to adapt it. So if you use Neodymium with Cucumber, you need to perform the switch to the newer version within your `DriverHooks` class since we only accept the new `Scenario` class. Use the following import: `import io.cucumber.java.Scenario`.
* Cucumber performed a major release so you also need to adapt you `pom.xml`. Replace the old adapter with the following line `<cucumber.options>--plugin io.qameta.allure.cucumber5jvm.AllureCucumber5Jvm</cucumber.options>`

### Content
**Features:**
* Add easy support for drag and drop e.g. sliders - #76 - [documentation](https://github.com/Xceptance/neodymium/wiki/Utility-classes#selenideaddons)
* Support ShadowDOM (Thanks to https://github.com/selenide/selenide for adding support) - #113 - [documentation](https://github.com/Xceptance/neodymium/wiki/Shadow-DOM-Testing)
* Add Method to get RemoteWebDriver - #115 - [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-context#WebDriver-and-browser)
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

## Version 3.5.0

Added some missing features and updated dependencies. :sparkles:

### Content
**Features:**
* Parse a specific path/key of the data set as custom object- #104 - [documentation](https://github.com/Xceptance/neodymium/wiki/Test-data-provider#complex-test-data-objects)
* Retry a whole chain after a StaleElementReferenceException occurs - #105 - [documentation](https://github.com/Xceptance/neodymium/wiki/Utility-classes#example-2)
* Added isSite function to Neodymium class - #108 - [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-context#site)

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

## Version 3.4.0

Sugar for test environments, WebDriver orchestration and data set usage :icecream:  

### Required Adaption
* Cucumber deprecated its API and we decided to switch to the new one. So if you use Neodymium with Cucumber you need to perform the switch to the newer version within your `DriverHooks` class since we only accept the new `Scenario` class. Nevertheless, we recommend to perform the other adaptions within the near future to have less work once the old API is dropped.
* We moved the static function `BrowserStatement.quitCachedBrowser()` to a better internal place, hence we added a better entry point `WebDriverUtils.quitReusableCachedBrowsers()` that should be used.

### Content
**Features:**
* Improved test environment support- #95 - [documentation](https://github.com/Xceptance/neodymium/wiki/Test-Environments#browser-specific-test-environment-configuration)
* Added a possibility to define the path of the data set file - #96 - [documentation](https://github.com/Xceptance/neodymium/wiki/Test-data-provider#data-set-file-location)
* Added a method to prevent the reuse of a WebDriver - #100 - [documentation](https://github.com/Xceptance/neodymium/wiki/How-to-set-up-a-WebDriver#teardown)

**Improvement:**
* Added a default message to AssertionErrors without a message in order to prevent being misled by the stacktrace for SelenideAddons.wrapAssertionError() - #99

**Bugfixes:**
* Removed misleading timeout in SelenideAddons.wrapAssertionError() - #101

**Updates:**
* Apache commons-csv 1.7 - #98
* Apache commons-text 1.7 - #98
* Apache Log4j 2.12.1 - #98
* Cucumber 4.7.2 - #98
* Google Guava 28.1-jre - #98
* Selenide 5.2.8 - #98
* SLF4J API 1.7.28 - #98
* SnakeYAML 1.25 - #98

## Version 3.3.1

The release fixes a bug introduced in Neodymium v3.3.0. :bug:

**Bugfixes:**
* Fixed a bug in DataUtils.get that resulted in a JsonSyntaxException when parsing strings containing spaces - #93

## Version 3.3.0

This release (re)adds support for logging, local Safaris and complex test data objects. :sunrise_over_mountains:

Furthermore, we moved the CucumberPico and the Log4j2 dependencies into Neodymium in order to avoid version incompatibilities and make their usage easier. Make sure to remove them from your automation project while updating.

**Features:**
* Complex object test data mapping  - #83 - [documentation](https://github.com/Xceptance/neodymium/wiki/Test-data-provider#test-data-objects)
* Move CucumberPico dependency into the library - #91 - Maven dependency should be removed
* Retrieve current browser type - #87 - [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-context#webdriver-and-browser)

**Bugfixes:**
* Enable local Safari WebDriver support- #86 - [documentation](https://github.com/Xceptance/neodymium/wiki/How-to-set-up-a-WebDriver#safari-webdriver-setup)
* Reenable logging in child projects - #80  - [documentation](https://github.com/Xceptance/neodymium/wiki/Logging) - Maven dependency should be removed

**Updates:**
* Selenide 5.2.3 - #88  
* Allure 2.12.1 - #88
* Cucumber 4.3.1 - #88  
* and some more - #88  

## Version 3.2.0

This release improves the support for third party SeleniumGrid vendors such as TestingBot and SauceLabs. 🤖

**Features:**
* Support for TestingBot - #77
* An easier possibility to tear down the current WebDriver - #78

**Bugfixes:**
* Prevent infinite authentication loop within environment proxy - #82
* Enable Chrome mobile device emulation for third party SeleniumGrid vendors - #77


**Updates:**
* Selenide 5.2.2 - #81  
* Cucumber 4.3.0 - #81  
* and some more - #81  

## Version 3.1.0

This release contains a lot of updates for the used dependencies. We also updated the dependencies for our example and template projects on GitHub, so please review them to find out what could be updated in your test project in order to use the latest and greatest :wink:

**Features:**
* Build support in Java 11 environments - #73
* Configure Selenide configuration for fastSetValue and clickViaJs in Neodymium's configuration #67
* Improve Appium (mobile) support - #71
* Retrieve a localization for a given locale - #65
* Possibility to reach your test environment (e.g. SauceLabs) via a special Proxy - #70

**Bugfixes:**
* Configuration/Overwriting neodymium.properties (reversed override order) - #74
* After step visible in Allure report - #17
* YAML reserved keyword auto conversion causes an error in localization initialization - #68
* `SelenideAddons.wrapAssertionError` did not attach screenshots and page source to the Allure report - #69

**Updates:**
* Selenide 5.1.0 - #70
* Allure 2.10.0 - #75
* Cucumber 4.2.3 - #48
* and nearly every other - #75

## Version 3.0.0

The major train is running again. 🚂woop... Woop... WOOP... 🎉

We improved and adjusted our ways to configure Neodymium again. Unfortunately those changes could require some changes. Make sure to implement the following:
* WebDriver configuration: Maybe you configured the path to the WebDriver executable or turned on the "keep browser open on failure" feature. All properties starting with `neodymium.webDriver` must be moved from `browser.properties` into `neodymium.properties`.
* ProxyConfiguration: Needs to be moved for `proxy.properties` into `neodymium.properties`
* Add the line `dev-*.properties` to your `.gitignore` file in order to prevent the development properties files to be committed and pushed by accident
* The collectionsTimeout configuration was removed since it not supported by Selenide anymore. (BTW: This is now also covered by the standard timeout setting)

**Features:**
* Configuration/Overwriting neodymium.properties is implemented in the following way:
  * the standard way via `config/neodymium.properties`
  * configure your development environment via  `config/dev-neodymium.properties` (This file should not be committed)
  * a temporary properties file to change the configuration for a single test case during runtime (ConfigFactory.setProperty("neodymium.temporaryConfigFile", "file:PATH/[temporaryFile].properties")
  * System.getProperties() (passing configuration properties via the `-D` switch on command line)
  * System.getenv() (set configuration properties via your your system environment e.g. PATH)
* Configuration/Overwriting browser.properties is implemented in the following way:
  * the standard way via `config/browser.properties`
  * configure your development environment via  `config/dev-browser.properties` (This file should not be committed)
* Configuration/Overwriting credentials.properties is implemented in the following way:
  * the standard way via `config/credentials.properties`
  * configure your development environment via  `config/dev-credentials.properties` (This file should not be committed)
* Some shortcuts to configure Selenide via the Neodymium class (e.g. Turn on SoftAssertion, Turn on web site manipulation via JavaScript)
* A condition to validate attributes of an element using a regular expression via `SelenideAddons.matchAttribute`
* A helper method to pass information to the Allure report `AllureAddons.addToReport`

**Bugfixes:**
* Fixed a bug that prevented the usage of some methods in Neodymium class since the were not implemented as static functions.

**Updates:**
* Selenide 5.0.0

## Version 2.1.0

**General**
* Increased unit test coverage
* Removed some unnecessary log output

**Features:**
* A condition to validate value attributes using a regular expression via `SelenideAddons.matchValue`
* Wrap jUnit assertion errors via `SelenideAddons.wrapAssertionError`

**Bugfixes:**
* Allure reports generated in Java project will contain screenshots and page sources again

## Version 2.0.0

We are pleased to announce that Neodymium has been released in version 2.0.0 🎉

This is a major release since we consolidated our API. Unfortunately with great changes comes breaking the former API.

So make sure to adjust the following items when you upgrade:
* Renaming of classes in the `neodymium.util` package to achieve a better understanding
  * e.g. `Driver` to `WebDriverUtils`
* Refactoring of the `Context.class`
  * Renamed to Neodymium
  * Static functions to access all fields and API functions e.g.:
    * `Neodymium.configuration()` to access the NeodymiumConfiguration
    * `Neodymium.localization("<localizationKey>")` to get the current translation for the `<localizationKey>`
    * `Neodymium.dataValue("<dataKey>")` to get value for the `<dataKey>` out of the current data set
* Renaming of our current main properties file from `test.properties` to `neodymium.properties`
* Scoping and renaming for our property keys. We renamed and scoped them accordingly to their usage within the framework. Please find the correct naming in the [documentation](https://github.com/Xceptance/neodymium/wiki/Neodymium-configuration-properties) or in our example [neodymium.properties](https://github.com/Xceptance/neodymium/blob/master/config/neodymium.properties) file.

**Changes:**
* Fixed some bugs in the ProxyConfiguration and added support for configuring sockets
* Removed usage of DesiredCapabilities to get rid of unnecessary console output during test execution

**Bugfixes:**
* Fixed a NPE when using `JavaScriptUtils.waitForReady()` without configuring a waiting animation selector.
* Fixed a NPE in NeodymiumLocalization when having an empty String as value

**Updates:**
* Allure 2.7.0
* Selenide 4.12.3
* JavaDoc 3.0.1

**Documentation:**
We covered some new topics in our [GitHub wiki](https://github.com/Xceptance/neodymium/wiki):
* [Neodymium Context](https://github.com/Xceptance/neodymium/wiki/Neodymium-context)
* [Neodymium Configuration](https://github.com/Xceptance/neodymium/wiki/Neodymium-configuration-properties)
* [Using JUnit Categories for Maven execution](https://github.com/Xceptance/neodymium/wiki/Build-with-Maven)
* [Visual Assert](https://github.com/Xceptance/neodymium/wiki/Visual-assert)

## Version 1.1.0

We are pleased to announce that Neodymium has been released in version 1.1.0 :tada:

## New features
***Element highlighting***
You can now watch your test case doing stuff. With the introduction of element highlighting you can now see which elements are currently selected by your test case. Thus you are able to debug your code line by line and see which elements are selected. Element highlighting does only apply for Selenide selectors. Both, element as well as collection highlighting is supported.

To activate element highlighting you need to adjust `config/test.properties` by adding `debug.highlight = true`. Note: activating element highlighting also reduces test execution speed as the highlighting is done in an animated way which needs some time to render.

***Test execution speed***
Now you can slow down test execution for debugging purpose. By adding `debug.highlight.duration = 500` (or any other reasonable value of course) to `config/test.properties` a waiting time of 500 milliseconds is applied for every Selenide selection. Thus the execution stops for the specified amount of time and continues after this time has expired.

***Insecure certificates***
Multi-browser support was extended to accept insecure certificates when necessary. The Boolean property must be set explicitly for your browser in order accept insecure certificates.

**Example:** `config/browser.properties`
```Properties
# .acceptInsecureCertificates:
#     A Boolean property that decides whether the web driver accepts insecure certificate or not.
#     The default behavior is the one of the used web driver.
#         true:  the browser accepts insecure certificates
#         false: the browser does not accepts insecure certificates
browserprofile.<browser tag>.acceptInsecureCertificates = true
```

***Additional browser options***
You can now specify additional browser arguments/options to your browser configuration. Note: Firefox uses a single dash `-` for arguments while Chrome uses a double dash `--` (`-headless` vs. `--headless`). Luckily Chrome does also support the single dash notation that's why we suggest to use always a single dash for arguments.
Furthermore since you can not have multiple arguments attributes you need to put them into a single line. Do so by concatenate them with a semicolon, see the example below.
```Properties
# .arguments: Additional command line arguments for the browser to apply.
#             As you can specify only on 'arguments' property for a browser at a time you need to chain multiple arguments.
#             Multiple arguments are chained by semicolon (";") e.g.: `-window-position=0,0 ; -window-size=400,300`
browserprofile.<browser tag>.arguments = -profile-directory=/path/to/profile; -headless;
```

***Maven central***
With this release Neodymium is available in [maven central](https://repo1.maven.org/maven2/com/xceptance/neodymium/). So you don't need any special repository entry in your projects pom to find Neodymium.

** Updates **
* Selenide to 4.12.2

## Version 1.0.0

Welcome to the v1.0.0 release of Neodymium-Library

We've spent a lot of work over the past month and we are happy to release a production ready version of Neodymium today :tada:

A lot of work was used to refactor the code towards a seamlessly JUnit integration and testing. Also we used the time to overthink some of the features to increase their usability. Thus some things have changed and may need your attention in your ongoing Neodymium projects.

**General**

**New features:**
* Added `@SuppressBrowsers` and `@SuppressDataSets`: annotate a class or method with to prevent automatic test multiplication for that scope
* Extended [Multi-browser support](https://github.com/Xceptance/neodymium/wiki/Multi-browser-support) to support **headless** mode for Firefox and Chrome
* Extended DataUtils e.g. beside `int asInt(String key)` there is now a function which will return a given default if the key was not found `int asInt(String key, int defaultValue)`
* Eclipse JUnit view can now changed to display tests as a tree (default) or a flat list representation

**Changes:**
* `@Browser` annotation was changed to define only one browser at a time, but you can now use this annotation repeatedly. Thus you may need to change your existing code.

**Bugfixes:**
* Clear context: context wasn't cleared before test execution

**Updates:**
* no dependencies were updated

## Version 0.2.1

**General**
* Added support for Java10 build environments
* Increased unit test coverage

**Features:**
* Added visual assert basic support
* Added function parentsWithoutSubElement to SelenidePlus

**Updates:**
* Using Cucumber 2.4.0

## Version 0.1.0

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

## Version 0.0.9 (beta)

**First release of Neodymium-Library.**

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
