Context is an helper class that gives you handy access to certain useful methods and properties as well as the current threads web driver object.

| Function | Description |
-----------|--------------
| int getWindowHeight() | retrieves the browsers window width |
| int getWindowWidth() | retrieves the browsers window height |


There are convenience functions that help to determine what's the current device is. Since website's are optimized for different devices categories today they might look different dependent on the device. So there is a need to distinguish the current look of the current site in order to use other or special locators for elements. Typically the browser window width will be used to determine how the web site appears.
The following methods can be used within the test case to react on the currents browsers width. 

`NOTE:` These values are default values which can be configured in the file `config/test.properties`

| Function | Description | 
|----------|-------------|
| boolean isMobile() | true if 0 <= width < 769 |
| boolean isTablet() | true if 769 <= width < 992 |
| boolean isDesktop() | true if width >= 992 |
| boolean isSmallDesktop() | true if 992 <= width < 1200 |
| boolean isLargeDesktop() | true if width >= 1200 |


## Localization (L10N)
The context class provides a function to assist with localization. The function `localizedText(String key)` retrieves a string for the key of the current locale. The mapping is stored within file `config/localization.yaml`.

Example: Consider having a site to test with different languages (English, Italian and French) and we need to check the underlying text of the login/logout link. The following yaml file contains the expected values in a special hierarchy.
First there is the locale (default, en_GB, it_IT, fr_FR). Each locale section contains sub sections that in turn may contain other sections. The localization feature now reads that file and uses the configured locale to determine which locale it should use for the current test.
To get the expected test for login button of the current locale one would write:
```Java
String expected = Context.localizedText("usermenu.login");
```

Depending of the set locale this would result in the different values that are provided inside the yaml file. For instance the locale is `it_IT` the function would retrieve `Accedi`. There is also a fallback mechanism that allows you to have some kind of global definitions. For instance the local `en_GB` does not have any value defined for the login text. In that case the `localizedText` function would try to search for a value for the locales `en` which is also undefined. Finally the `default` locale would be used to find a value. Note: 

```YAML
default:
    usermenu:
        login: Login
        logout: Logout
    countryselector:
        text: NONE # This is not on US and that is right now our default

# Great Britian
en_GB:
    countryselector:
        text: English (United Kingdom)
        
# Italy        
it_IT:
    usermenu:
        login: Accedi
        logout: Esci
    countryselector:
        text: italiano (Italia)

# France
fr_FR:
    usermenu:
        login: Connexion
        logout: Déconnexion
    countryselector:
        text: français (France)
```