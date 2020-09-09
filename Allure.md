[[Allure|https://github.com/allure-framework/allure2]] is a test report tool that creates a nifty HTML report from test execution results. Allure also brings some Java programming features that allows you to define test steps and add parameters and attachments that can enhance the created report. See the [[Allure documentation|https://docs.qameta.io/allure]] for more details.

[[images/allure_demo_report_overview.png|alt=allure_report_example]]
Check out their [[demo report|https://demo.qameta.io/allure/]]

Reports are generated via Maven command `mvn clean test allure:report` which will clean the project, execute tests and finally generate the report from test results. Since Allure writes their own test results besides the JUnit results, the tool needs to be integrated into the test cycle. Maven Surefire is a Maven plugin which covers the unit test phase during the build lifecycle. Please get the latest supported configuration from [[https://github.com/Xceptance/neodymium-library/blob/master/pom.xml]] and update your Neodymium project pom.xml on demand.

### Structure the Allure Report using Steps
Defining steps
 
Each Allure Step in the test ware creates an expand- and collapsable report item at the execution place. It hides all reported actions within the step by default when it is collapsed and can be expanded to dive deeper into the test execution actions and nested steps. Thus the report can also show sections of the test case execution to get a better overview about how the test case runs along the system under test. It is s good idea to describe each method by a short name to make this later visible in the report for investigation needs. Also specific method parameters can be made visible and thus make the report more readable.
There are different ways to define the steps of your test case. These will appear in the report later on. The first way is to use the `@Step` annotation on the method that represents a step in your test:  
```Java
@Step("FirstStep")
public void myFirstStep()
{
	// do stuff
}
```

The second way is to use a step() method that passes the step description to the annotation:

```Java
public void myTest()
{
	step("first step");
	// do stuff in this section
	
	step("second step");
	// do stuff in the next section
}

@Step("step: {stepParameter}")
public void step(String stepParameter)
{
}
```

### Describing your test cases with annotations
Allure also provides several other annotations that can help you enhance your test report. The following annotations need to be applied to your test case. 

```Java
@Owner("Lisa Smith")
@Severity(SeverityLevel.BLOCKER)
@Tag("smoke")
@Tag("registered")
@Description("place an order as a registered shop user")
public class RegisteredOrderTest extends AbstractTest
{
}
```

Furthermore, you can add general, issue and test management system (TMS) links via annotation that will appear in your test report. Of course this approach would require to maintain the bugs within the test ware itself which could make huge effort and may get quickly outdated.

```Java
@TmsLink("end-of-script-developer-and-now")
@Issue("148")
@Link(url = "https://ask.xceptance.de/t/end-of-script-developer-and-now/148", type = "custom", name = "DemoLink")
public class HomePageTest extends AbstractTest
{
}
```

To use the TmsLink and Issue annotations you need to specify the urls of the systems in your `pom.xml` as below.

```xml
<systemPropertyVariables>
    <allure.results.directory>${project.build.directory}/allure-results</allure.results.directory>
    <allure.link.issue.pattern>https://ask.xceptance.de/t/{}</allure.link.issue.pattern>
    <allure.link.tms.pattern>https://ask.xceptance.de/t/{}</allure.link.tms.pattern>
    <selenide.reports>${project.build.directory}/selenide-results</selenide.reports>
</systemPropertyVariables>
```

### Reports
For more information on Allure reports. Look [here](https://github.com/Xceptance/neodymium-library/wiki/Allure-reports).
