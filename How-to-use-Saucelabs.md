Demo sauce labs

SauceLabs is a cloud based browser provider that you can use to execute browser based tests. SauceLabs provides real and emulated devices like personal computer, tablets and cell phones with different configurations. You can choose the operating system as well as the browser that should be used for test execution.
With our multi browser support we are able to execute the browser based tests automatically in the cloud.

To be able to use SauceLabs for test execution you need to provide an account in the file `config/credentials.properties`. Instead of entering you password you need to record an access key. That key can be obtained from your account user settings on their website.

```
## Sauce Labs Credentials
browserprofile.testEnvironment.saucelabs.url = https://ondemand.saucelabs.com:443/wd/hub
browserprofile.testEnvironment.saucelabs.username = 
browserprofile.testEnvironment.saucelabs.password =
```
**Note**: Please note the properties `saucelabs`

In order to use a saucelabs based browser you need to configure that specific browser in `browser.properties` by adding the testEnvironment property.

Example: The following configuration will use a Google Chrome browser of version 50.0 on SauceLabs. A test case that you annotate with `@Browser({"Chrome_SauceLabs"})` will be executed on SauceLabs.
```
browserprofile.Chrome_SauceLabs.name = Chrome 50@saucelabs
browserprofile.Chrome_SauceLabs.browser = chrome
browserprofile.Chrome_SauceLabs.version = 50.0
browserprofile.Chrome_SauceLabs.testEnvironment = saucelabs
```

In your account setting on SauceLabs you can find you personal access key by clicking the show button that allows you to access their service in a programmatic way. Please keep your access key secret.

------------------------------------------------------------


![SauceLabs acceess key](images/chrome_2018-01-04_18-03-25.png "Access Key")