Within the file `config/browser.properties` you can setup the browsers used throughout testing.

## Set up a specific WebDriver
Therefor you have to download and provide a specific [[Selenium WebDriver|http://www.seleniumhq.org/projects/webdriver/]].

You can download the common ones here:
* [[ChromeDriver|https://sites.google.com/a/chromium.org/chromedriver/downloads]]
* [[GeckoDriver (Firefox)|https://github.com/mozilla/geckodriver/releases]]
* [[InternetExplorerDriver|https://www.microsoft.com/en-us/download/details.aspx?id=44069]]
* [[GhostDriver (PhantomJS)|https://github.com/detro/ghostdriver/releases]]

After downloading you can configure them in the `config/neodymium.properties` file.
Find the line that is matching the WebDriver of your choice
e.g. `neodymium.webDriver.chrome.pathToDriverServer =  C:/dev/webdriver/chromedriver.exe`

## Setup a specific browser
Sometimes the browser of your choice is not configured in your system path and the WebDriver is not able to find it. Or you would like to test a certain browser e.g. a developer edition or an extended service release. You need to configure the path to the browser in the `config/neodymium.properties` file. 

e.g. `neodymium.webDriver.firefox.pathToBrowser =  C:/Program Files (x86)/Mozilla Firefox/firefox.exe`

More documentation on the settings within the `config/neodymium.properties` can be found on the [[Neodymium configuration properties]] page.

## Safari WebDriver setup 
Please follow the required steps from [[Testing with WebDriver in Safari|https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari]] out of the Apple developer documentation to enable Safari on your Mac.

Once the Safari WebDriver is available you just need to configure a browser profile within the `config\browser.properties` file. This could look like the following profile.

```properties
  browserprofile.Safari_1024x768.name = Local Safari 1024x768
  browserprofile.Safari_1024x768.browser = safari
  browserprofile.Safari_1024x768.screenResolution = 1024x768
``` 