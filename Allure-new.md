[[Allure|https://github.com/allure-framework/allure2]] is a test report tool that creates a nifty HTML report from test execution results. Allure provides a Java API to define steps to structure your report and document the test execution. Additionally, attachments like screenshots and the page source  can be added to the report. See the [[Allure documentation|https://docs.qameta.io/allure]] for more details.

[[images/allure_demo_report_overview.png|alt=allure_report_example]]
Check out their [[demo report|https://demo.qameta.io/allure/]]

## How to configure Allure
The Allure plugin could be configured in several ways. Please see their [[documentation|https://docs.qameta.io/allure#_configuration_3]] for more details. In the following example we use Maven to define configuration for version (2.5.0) of the resulting report template as well as the output folder for Allure's result files.

```XML
<build>
    <plugins>
        <plugin>
            <groupId>io.qameta.allure</groupId>
            <artifactId>allure-maven</artifactId>
            <version>2.9</version>
            <configuration>
                <reportVersion>2.5.0</reportVersion>
                <resultsDirectory>${project.build.directory}/allure-results</resultsDirectory>
            </configuration>
        </plugin>   
    </plugins>
</build>
```
 
 Since Allure writes their own test results besides once from JUnit the tool needs to be integrated into test cycle. Maven Surefire is a Maven plugin which covers test phase in lifecycle. You also need to add the following configuration to your pom.xml in order to get Allure reports working. 

```XML
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
    <aspectj.version>1.8.10</aspectj.version>
</properties>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.20.1</version>
            <configuration>
                <forkCount>4</forkCount><!-- parallel test execution -->
                <reuseForks>false</reuseForks>
                <argLine>-javaagent:"${settings.localRepository}/org/aspectj/aspectjweaver/${aspectj.version}/aspectjweaver-${aspectj.version}.jar"</argLine>
                <properties>
                    <property>
                        <name>listener</name>
                        <value>io.qameta.allure.junit4.AllureJunit4</value>
                    </property>
                </properties>
                <systemProperties>
                    <property>
                        <name>allure.results.directory</name>
                        <value>${project.build.directory}/allure-results</value>
                    </property>
                </systemProperties>
            </configuration>
            <dependencies>
                <dependency>
                    <groupId>org.aspectj</groupId>
                    <artifactId>aspectjweaver</artifactId>
                    <version>${aspectj.version}</version>
                </dependency>
                <dependency>
                    <groupId>org.apache.maven.surefire</groupId>
                    <artifactId>surefire-junit47</artifactId>
                    <version>2.20.1</version>
                </dependency>
            </dependencies>
        </plugin>
    </plugins>
</build>
```

## Structure the Allure Report using Steps
Each Allure step in the test project creates an line item within the report when executed. Such an item can be expand- and collapsable if it contain other steps. It hides all reported sub steps when it's collapsed and can be expanded to deep dive into the test execution actions. Thus the report can show grouped actions as sections of the test case execution to get a better overview about how the test case runs along the system under test. 
We recommend to annotate each method with the `@Step` annotation and add a short description make it visible in the report in case of needed investigations. You can also use the methods parameters in the description to provide all necessary information on the first look.

There are different ways to define steps of your test case that are later on visible in the report. You can give functions static annotation 

```Java
@Step("Simple action")
public void mySimpleAction()
{
    // do something that would occur within the step "Simple action" in the report
}
```

```Java
@Step("Simple action with: '{parameter}'")
public void mySimpleActionWithParameter(Object parameter)
{
    // do something that would occur within the step "Simple action with: 'parameter.toString()'" in the report
    // the @Step annotation will call the toString method of the passed parameter to add the needed information to the report
}
```

The second way is to utilize a method that passes the step information to the annotation. Neodymium provides such methods via the `AllureAddons` class:

```Java
@Test
public void myTest1()
{
    AllureAddons.addToReport("first part");
    // do something that would occur after the step "INFO: {first part}" in the report

    AllureAddons.addToReport("second part");
    // do other things that would occur after the step "INFO: {second part}" in the report
}
```

If you want to wrap a complete section within a step you could use the following funtionality.

```Java
@Test
public void myTest2()
{
    AllureAddons.step("first part" () -> {
        // do something that would occur within the step "first part" in the report
    });

    AllureAddons.step("second part"() -> {
        // do other things that would occur within the step second part}" in the report 
    });
}
```

## Describing your test cases with annotations
Allure provides several annotations that help you to enhance your test report. The following annotations need to be applied to your test case. 

```Java
@Owner("Lisa Smith")
@Severity(SeverityLevel.BLOCKER)
@Tag("smoke")
@Tag("registered")
public class RegisteredOrderTest extends AbstractTest
{
}
```

Furthermore, you can add general, issue and test management system (TMS) links that help you to match other places of information with your test report. 
```Java
@TmsLink("end-of-script-developer-and-now")
@Issue("148")
@Link(url = "https://ask.xceptance.de/t/end-of-script-developer-and-now/148", type = "custom", name = "DemoLink")
public class HomePageTest extends AbstractTest
{
}
```

To use the TmsLink and Issue annotations you need to specify the urls of the systems in your `pom.xml` as below.
```XML
<systemPropertyVariables>
    <allure.results.directory>${project.build.directory}/allure-results</allure.results.directory>
    <allure.link.issue.pattern>https://ask.xceptance.de/t/{}</allure.link.issue.pattern>
    <allure.link.tms.pattern>https://ask.xceptance.de/t/{}</allure.link.tms.pattern>
    <selenide.reports>${project.build.directory}/selenide-results</selenide.reports>
</systemPropertyVariables>
```

## How to measure timings of certain actions
Allure support steps are used to structure the test case. Steps are basically annotated functions but they appear in the report and their runtime will be measured. So you can see which step took what time to finish. See the following example.

```Java
public class SampleTest
{
    @Test
    public void testMethod()
    {
        step1();
        step2();
    }

    @Step
    public void step1()
    {
        step2();
    }

    @Step
    public void step2()
    {
        step3();
    }

    @Step
    public void step3()
    {
    }
}
```
This code will be displayed in the report as in the following screenshot

[[images/step_example.png|alt=Steps example]]

More details about steps and other see the official Allure documentation about [[Steps|https://docs.qameta.io/allure#_steps]]

## How to generate and display reports
To create a report run the Maven goal `mvn allure:report` after a test run. That command will create `/target/site/allure-maven-plugin` folder with the index.html file but it doesn't execute the tests. 
As most browser block the local reloading of javascript by default it is not possible to open this index.html file.
To execute tests and create a report you should use `mvn clean test allure:report` that will clean the project, execute tests and finally generate the report from test results in the `allure-results` directory.
If you want to get a history use `mvn test allure:report`. The folders in the `target` directory are not deleted and new test results files are added.
Now you have to execute `mvn allure:report`. It creates the `/target/allure-results` and the `/target/site/allure-maven-plugin` folder.
Copy the `history` folder from `/target/site/allure-maven-plugin` directory to `/target/allure-results`.
Execute `allure serve <path-to>\target\allure-results` or in the project directory/target `allure serve`.
The history folder has been copied so you can see trend graphs showing the results of the test execution over the past iterations. 

[[images/allure_report_trend.png|alt=Trend example]]

In order to get the graph created during `allure:report` you need to provide the result (history) files of the previous test executions. To accomplish that in an easy way we provide a script in example and template project that does the necessary file copy actions. For Linux/MacOS you need to run `testAndBuildReport.sh`. For Microsoft Windows os you need to run `testAndBuildReport.bat`.
These scripts copy the required files to their destination and run maven afterwards (`mvn test allure:report` to be precise)  