## Multi browser support

Multi browser support enables you to execute your test with different browser configurations. Notice the `@Browser` annotation in the example below. Every listed string of that ordered list references a specific browser configuration (see [Browser configuration](#browser-configuration))
```java
@RunWith(NeodymiumRunner.class)
@Browser(
    {
        "Firefox", "Chrome", "InternetExplorer"
    })
public class MyTests
{
    @Test
    public void testMethod()
    {
        // implementation
    }
}
```
On execution each `@Test` method will be automatically executed with each annotated browser configuration. 
Neodymium creates the browser instance according to the configuration, injects the resulting web driver in Selenide framework and clear them up afterwards.

![fdg](images/eclipse_2017-11-30_15-44-13.png)


### Browser configuration
Browser configurations are stored in the file `config/browser.properties`
Since it is a property file a special format is needed to define a configuration.

Format: `browserprofile.<configuration tag>.<property>`

* `browserprofile` is a static prefix that must be used for every configuration.
* `<configuration tag>` is a user defined string that is later on used to be referred with `@Browser` annotation
> **Note:** This `<configuration tag>` must not contain any white space characters.
* `<property>` is one of the listed below

| Property | Mandatory | Description |
| -------- | ---------:| --------- |
| name | YES | is a more detailed name of this browser/device test
| browser | YES | determines what browser will be used for this test. valid values = iphone, ipad, android, firefox, chrome, internetexplorer, safari
| version | YES if used for device emulation | determines which version of the browser should be used **OR** determines the version of the OS of an emulated device by default version references the browser version, but in case of saucelabs device emulation usage it may be used for the OS version instead
| browserResolution | NO | determines width and height of the browser window. If not specified the default will be used instead not applicable for mobile device emulation can be defined as e.g. 1200x900 or 1200X900 or 1200,900
| screenResolution | NO | determines width and height of the emulated operating system only applicable for Windows, Linux and MacOS devices can be defined as e.g. 1280x1024 or 1280X1024 or 1280,1024
#### Example
```properties
browserprofile.Chrome.name = chrome 
``` 