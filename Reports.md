## Reports

Automated tests need good reporting so that the test results are meaningful. For this purpose, we use the well-known [Allure](Allure) framework. 
We have a short guide on how to set up [Allure](Allure-in-POM). 
To get even more insights into your test results we enriched the reports by additional data. This article is about the additional features we have added and how to use them.

### Add links to Report

Sometimes it is necessary to know the exact link a step in the automation opened and sometimes it's just convenient to jump into a flow at a certain point. For this we have created a function which adds the currently displayed link as a step to the Allure report.
As soon as it is activated, every time a new page is called, a link to exactly this page is stored in the report. This way you can see if the link is correct and even open the page to have a look at it.
This is activated per default but can be deactivated via the `neodymium.report.enableStepLinks` property in the [Neodymium configuration](Neodymium-configuration-properties).


### Error Message Details

Allure and Selenide do not work very well together in terms of error message. The typical Selenide error message contains the path to the screenshot, the cause and the set timeout.
The message of the cause is not consistent over different browsers and the screenshot path makes each message unique. Those will blow up the heading of an error in the allure report. Also the automated grouping in the allure categories tab will not work and count every error as a unique issue.

To address this, we added a switch to (de)activate some of the error details of Selenide, leaving only the original message and the timeout for the report.

This feature is active per default but can be deactivated in the `neodymium.properties` using 
```
neodymium.report.showSelenideErrorDetails = false.
```