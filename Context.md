Context is an helper class that gives you handy access to certain useful methods and properties as well as the current threads web driver object.

| Function | Description |
-----------|--------------
| Dimension getViewportSize() | current **viewport** width and height packaged as Dimension object |
| Dimension getPageSize() | current **page** width and height packaged as Dimension object |
| Dimension getWindowSize() | current **window** width and height packaged as Dimension object |

There are convenience functions that help to determine what's the current device is. Since website's are optimized for different devices categories today they might look different dependent on the device. So there is a need to distinguish the current look of the current site in order to use other or special locators for elements. Typically the browser window width will be used to determine how the web site appears.
The following methods can be used within the test case to react on the currents browsers viewport width. 

**NOTE**: These values are default values which can be configured in the file `config/test.properties`

| Function | Description | 
|----------|-------------|
| boolean isMobile() | true if 0 <= width < 769 |
| boolean isTablet() | true if 769 <= width < 992 |
| boolean isDesktop() | true if width >= 992 |
| boolean isSmallDesktop() | true if 992 <= width < 1200 |
| boolean isLargeDesktop() | true if width >= 1200 |