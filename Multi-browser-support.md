## Multi browser support

Multi browser support enables you to execute your test with different browser configurations. Notice the `@Browser` annotation in the example below. The string references a specific browser configuration. (see [Browser profile configuration](#browser-profile-configuration) )
You also can `@SuppressBrowsers` which will disable multi browser for the method or class. Be aware that `@SuppressBrowsers` on a class can be overridden on method scope by annotating a `@Browser` to a method.

```java
@Browser("Firefox_large")
@Browser("Chrome_large")
@Browser("InternetExplorer_small")
public class MyTests
{
    @NeodymiumTest
    public void testMethod()
    {
        // implementation
    }
    
    @NeodymiumTest
    @SuppressBrowsers
    public void noBrowserTest()
    {
    }
}
```
On execution each `@NeodymiumTest` method will be automatically executed with each annotated browser configuration. 
Neodymium creates the browser instance according to the configuration, injects the resulting web driver in Selenide framework and clear them up afterwards.

![eclipse_junit](images/eclipse_multibrowser_junit_view.png)

BTW: The `@Browser` annotation can be inherited from a parent class and if needed you can overwrite it in the test class.

In case you don't want to run the test for all available browsers but to randomly select some of them for every test execution, you can use `@RandomBrowser` annotation. This allows you to select a number of randomly selected browsers.

Furthermore, you can filter which browser should be used for testing with the property `neodymium.webDriver.browserFilter`. This property allows you to provide a list of specific browsers to use for your tests. As a result, only tests that are explicitly annotated for a particular browser will be executed with that browser.
For the example above `neodymium.webDriver.browserFilter = Firefox_large, Chrome_large`, would only execute the test with Firefox and Chrome.
If you take the example above, and you were to set the property to `neodymium.webDriver.browserFilter = Firefox_large, Chrome_large`, the test would only run on Firefox and Chrome. The Internet Explorer would be ignored.

### Browser profile configuration
Browser configurations are stored in the file `config/browser.properties`. Since it is a property file a special format is needed to define a configuration.

You can overwrite it the following way:
 * the standard way via `config/browser.properties`
 * configure your development environment via `config/dev-browser.properties` (This file should not be committed)

Format: `browserprofile.<configuration tag>.<property>`

* `browserprofile` is a static prefix that must be used for every configuration.
* `<configuration tag>` is a user defined string that is later on used to be referred with `@Browser` annotation
* **NOTE:** This `<configuration tag>` must not contain any white space characters. Also, it's treated case-sensitive.
* `<property>` is one of the listed below

| Property | Mandatory | Description |
| -------- | ---------:| --------- |
| name | YES | A more detailed name of this browser/device test. This name will be used for reporting. |
| browser | YES | Determines what browser will be used for this test. Valid values are `iphone`, `ipad`, `android`, `firefox`, `chrome`, `internetexplorer`, `safari`. |
| version | YES if used for device emulation | Determines which version of the browser should be used **OR** determines the version of the OS of an emulated device by default version references the browser version, but in case of saucelabs device emulation usage it may be used for the OS version instead. |
| browserResolution | NO | Determines width and height of the browser window. If not specified the default will be used instead not applicable for mobile device emulation can be defined as e.g. `1200x900` or `1200X900` or `1200,900`. |
| screenResolution | NO | Determines width and height of the emulated operating system only applicable for Windows, Linux and MacOS devices can be defined as e.g. `1280x1024` or `1280X1024` or `1280,1024`. |
| platform | NO | Defines on which (emulated) platform the test should run. See [SauceLabs Platform-Configurator](https://wiki.saucelabs.com/display/DOCS/Platform+Configurator) for further more information. |
| deviceOrientation | NO | Defines the screen orientation, only for mobile/tablet device emulation valid values: `portrait` or `landscape`. |
| testEnvironment | NO | Determines where the testcase will be executed, possible values are `local` and `saucelabs`. **NOTE**: you only need to set this property if you want to use saucelabs as test environment. by default the value `local` is assumed. |
| chromeEmulationProfile | NO | A special property that contains a device name that should be emulated. This property is for chrome only. See chrome device emulation features for valid strings. **NOTE**: Currently are only from chrome predefined devices supported. |
| pageLoadStrategy | NO | This property defines when the web driver will return from a page load. Value can be normal, eager or non <ul><li>`normal`: (default) call returns when load event was fired</li><li>`eager`:  returns when DOMContentLoaded event was fired</li><li>`none`: returns immediately</li></ul>. |
| headless | NO | Boolean propertey that determines if the browser should run in headless mode. Default value is false. **NOTE**: Currently only supported for Firefox and Chrome. |
| acceptInsecureCertificates | NO | A boolean property that decides whether the web driver accepts insecure certificate or not. The default behaviour is the one of the used web driver. <ul><li>`true`: the browser accepts insecure certificates</li><li>`false`: the browser does not accepts insecure certificates</li></ul>. |
| arguments | NO | Additional command line arguments for the browser to apply. As you can specify only on 'arguments' property for a browser at a time you need to chain multiple arguments. Multiple arguments are chained by semicolon (";") e.g.: `-window-position=0,0 ; -window-size=400,300`<br>Google Chrome uses arguments starting with a double dash (e.g. `--headless`) while Mozilla Firefox uses as single dash. However Chrome even understands arguments without a leading dash while Firefox needs to have the dash in front of arguments. With that said it is preferred to use a single dash for each argument regardless the browser you are configuring. |
| downloadDirectory | NO | You might want to alter the standard download folder. NOTE: this is only supported by Firefox and Chrome  |
| driverArgs | NO | Most of webdrivers offer to pass arguments to reduce/increase webdriver logs, redirect them to separate file, change port, limit allowed origins, etc. To see what are offered by the webdriver of your choice, please execute <path to webdriver> --help command in terminal. These arguments you can now pass to the webdriver via `driverArgs` property of browser profile.|


#### Example
```properties
# latest Google Chrome local in 1600x1200
browserprofile.Chrome_1600x1200.name = Chrome 1600x1200
browserprofile.Chrome_1600x1200.browser = chrome
browserprofile.Chrome_1600x1200.browserResolution = 1600x1200

# latest Firefox local in 1500x1000
browserprofile.Firefox_1500x1000.name = Firefox 1500x1000
browserprofile.Firefox_1500x1000.browser = firefox
browserprofile.Firefox_1500x1000.browserResolution = 1500x1000
```

### Global browser profile configuration
The following properties can be configured on a global level. A specific configuration on browser profile level will override the global value.
Please check the "Browser profile configuration" section above for more details regarding the properties and their usage.

```properties
browserprofile.global.pageLoadStrategy = normal|eager|none
browserprofile.global.headless = true|false
browserprofile.global.acceptInsecureCertificates = true|false
browserprofile.global.browserResolution = 1200x900
```

### Browser preference configuration

For Chrome and Firefox it's possible to configure a list of preferences stored in `config/browser.properties`.

A list of all preferences for Chrome can be found [here](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/common/pref_names.h).

For Firefox check `about:config` in your actual Firefox browser. Please be aware that different browsers use different preference keys.

Also, please keep in mind that the download folder can be set via properties directly, but also via preferences. If both are set, the `browserprofile.<browserprofile>.downloadDirectory` property is used.

#### Examples
```properties
# Multiple preferences are chained by semicolon (";").
browserprofile.Chrome.preferences = browser.show_home_button=true ; homepage=https://www.xceptance.com ; homepage_is_newtabpage=false;

browserprofile.Firefox.preferences = browser.startup.homepage=https://www.xceptance.com ; geo.enabled=true

```
