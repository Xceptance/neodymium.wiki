## Highlight and Wait
Sometimes debugging or analyzing a test automtion using Selenium based WebDriver can be cumbersome. You can't see which was the last selector that matched or the test execution is so fast that your are not able to see whats happening. For such cases we added the following feature. 

###Highlighting the current selection
Every element matching the current selector wiull be marked. This means that a chain of Selenide selectors results in a chain of highligted elements. For example the following `$('body').find('header');` will result in two highlights the first will mark the whole body while the second will mark only the header. 
Highlighting an element takes as long as the configured duration. Afterwards the highlights are reset so that nothing interferres with the next action.
In case no duration is specified we use 100 milliseconds as default duration.

### Configuration
The configurations are stored in the file `config/test.properties`

| Property |  Description |
| -------- | ------------ |
| debug.highlight | a boolean that decides wether or not a highlighting is activated |
| debug.highlight.duration | is the duration of the highlight in milliseconds |

#### Example
```properties
debug.highlight = true
debug.highlight.duration = 100
``` 