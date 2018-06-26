## Highlight and Wait

Sometimes debugging or analyzing a test automtion using Selenium based WebDriver can be cumbersome. You can't see which was the last selector that matched or the test execution is so fast that your are not able to see whats happening. For such cases we added the following two features. 

###Waiting
Waiting is a mechanism that slows the test execution by adding an implicit wait after key actions: click, type and navigate.

###Highlight
The second feature is highlighting the current selection. Highlighting marks every element matching the current selector this means that a chain of Selenide selectors results in a chain of highligted elements. For example the following `$('body').find('header');` will result in two highlights the first will mark the whole body while the second will mark only the header. 
Highlighting an element takes as long as the configured waiting time before the highlights are reset inorder that it does not interferre with the next action.

### Configuration
The configurations are stored in the file `config/test.properties`

| Property |  Description |
| -------- | ------------ |
| implicitWait | is the time in milliseconds that will be waited after key interactions |
| highlightSelectors | a boolean that decides wether or not a highlighting is activated |

#### Example
```properties
implicitWait = 100
highlightSelectors = true
``` 