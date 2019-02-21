SauceLabs is a cloud based browser provider that you can use to execute browser based tests. SauceLabs provides real and emulated devices like personal computer, tablets and cell phones with different configurations. You can choose the operating system as well as the browser that should be used for test execution.
With our multi browser support we are able to execute the browser based tests automatically in the cloud.

To be able to use SauceLabs for test execution you need to provide an account in the file `config/credentials.properties`. Instead of entering you password you need to record an access key. That key can be obtained from your account user settings on their website.

In case you need to overwrite those credentials within your development environment you can do it the following way:
 * the standard way via `config/credentials.properties`
 * configure your development environment via `config/dev-credentials.properties` (This file should not be committed)

```ini
## Sauce Labs Credentials
browserprofile.testEnvironment.saucelabs.url = https://ondemand.saucelabs.com:443/wd/hub
browserprofile.testEnvironment.saucelabs.username = 
browserprofile.testEnvironment.saucelabs.password =
```
**NOTE**: Please note the property key names contain `saucelabs` which will be used later on to reference that configuration

In order to use a saucelabs based browser you need to configure that specific browser in `browser.properties` by adding the testEnvironment property.

Example: The following configuration will use a Google Chrome browser of version 50.0 on SauceLabs. A test case that you annotate with `@Browser("Chrome_SauceLabs")` will be executed on SauceLabs.
```ini
browserprofile.Chrome_SauceLabs.name = Chrome 50@saucelabs
browserprofile.Chrome_SauceLabs.browser = chrome
browserprofile.Chrome_SauceLabs.version = 50.0
browserprofile.Chrome_SauceLabs.testEnvironment = saucelabs
```

In your account setting on SauceLabs you can find you personal access key by clicking the show button that allows you to access their service in a programmatic way. Please keep your access key secret.

------------------------------------------------------------


[[images/saucelabs_accesskey.png|alt=Access Key]]

##Proxy setup
In case you need to access the test environment of your choice via a proxy, you are able to configure the proxy using the following settings.
```ini
# boolean to activate the proxy usage
browserprofile.testEnvironment.saucelabs.proxy = true
browserprofile.testEnvironment.saucelabs.proxy.host = PROXY_HOST 
browserprofile.testEnvironment.saucelabs.proxy.port = 8500
browserprofile.testEnvironment.saucelabs.proxy.username = PROXY_USERNAME
browserprofile.testEnvironment.saucelabs.proxy.password = PROXY_PASSWORD
```
**NOTE**: Please note the property key names contain `saucelabs` which will be used later on to reference that configuration