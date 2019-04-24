TestingBot is a cloud based browser provider that you can use to execute browser based tests. TestingBot provides real and emulated devices like personal computer, tablets and cell phones with different configurations. You can choose the operating system as well as the browser that should be used for test execution.
With our multi browser support we are able to execute the browser based tests automatically in the cloud.

To be able to use TestingBot for test execution you need to provide an account in the file `config/credentials.properties`. Instead of entering you password you need to record an access key. That key can be obtained from your account user settings on their website.

In case you need to overwrite those credentials within your development environment you can do it the following way:
 * the standard way via `config/credentials.properties`
 * configure your development environment via `config/dev-credentials.properties` (This file should not be committed)

```ini
## TestingBot Credentials
browserprofile.testEnvironment.testingbot.url = https://hub.testingbot.com/wd/hub
browserprofile.testEnvironment.testingbot.username = TESTINGBOT_KEY
browserprofile.testEnvironment.testingbot.password = TESTINGBOT_SECRET
```
**NOTE**: Please note the property key names contain `testingbot` which will be used later on to reference that configuration

In order to use a TestingBot based browser you need to configure that specific browser in `browser.properties` by adding the testEnvironment property.

Example: The following configuration will use a Google Chrome browser of version 50.0 on TestingBot. A test case that you annotate with `@Browser("Chrome_TestingBot")` will be executed on TestingBot.
```ini
browserprofile.Chrome_TestingBot.name = Chrome 50@testingbot
browserprofile.Chrome_TestingBot.browser = chrome
browserprofile.Chrome_TestingBot.version = 50.0
browserprofile.Chrome_TestingBot.testEnvironment = tesingbot
```

In your account on TestingBot you can find you personal access key and secret that allows you to access their service in a programmatic way. You need to add them to the configuration above. Please keep your credentials secret. 

------------------------------------------------------------


[[images/testingbot_accesskey.png|alt=Access Key]]

##Proxy setup
In case you need to access the test environment of your choice via a proxy, you are able to configure the proxy using the following settings.
```ini
# boolean to activate the proxy usage
browserprofile.testEnvironment.testingbot.proxy = true
browserprofile.testEnvironment.testingbot.proxy.host = PROXY_HOST 
browserprofile.testEnvironment.testingbot.proxy.port = 8500
browserprofile.testEnvironment.testingbot.proxy.username = PROXY_USERNAME
browserprofile.testEnvironment.testingbot.proxy.password = PROXY_PASSWORD
```
**NOTE**: Please note the property key names contain `testingbot` which will be used later on to reference that configuration