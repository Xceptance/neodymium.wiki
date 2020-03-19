## What is Allure reports
[[Allure|https://github.com/allure-framework/allure2]] is a test reporting framework which creates HTML reports from test execution results.

## How to configure Allure
The Allure plugin could be configured in several ways. Please see their [[documentation|https://docs.qameta.io/allure#_configuration_3]] for more details. In the following example Maven configuration we define the version (2.5.0) of the resulting report template as well as the output folder for Allure's result files.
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


## How to measure timings of certain actions
Allure supports steps to structure the test case. Steps are basically annotated functions but they appear in the report and their runtime will be measured. So you can see which step took what time to finish. See the following example.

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


## How to run it
To create a report you run the Maven goal `mvn allure:report`. That command will scan the test execution results and create the HTML report. Actually this command does not execute the tests. A more common command to execute tests and create report is `mvn clean test allure:report` that will clean the project execute tests and finally creates the report.

## History
Allure reports can have a trend graph that indicates test execution results over the past iterations. 

[[images/allure_report_trend.png|alt=Trend example]]

In order to get the graph created during `allure:report` you need to provide the result (history) files of the previous test executions. To accomplish that in an easy way we provide a script in example and template project that does the necessary file copy actions. For Linux/MacOS you need to run `testAndBuildReport.sh`. For Microsoft Windows os you need to run `testAndBuildReport.bat`.
These scripts copy the required files to their destination and run maven afterwards (`mvn test allure:report` to be precise)  

## How to display Reports

Displaying the HTML report on your local machine provides some challenges. As most browser block the local reloading of javascript by default. There are two different solutions to be able to look at your report locally, without compromising your security. 

First of there is the `mvn allure:serve` command. You have to run this command in your project folder. Allure will then create a local Jetty server instance and copy the report of your tests to it.  Afterwards it will open your default browser and display the report. Your data will be lost after the server instances is closed again. Preventing you from looking at it later or using it for the trend graph.

The second solution is to create a simple HTTP server via phyton. For this you need to have a version of phyton installed. On PCs operating on MacOS or Linux, Python is installed by default. On Windows PCs you need to install it. You can download it from [here](https://www.python.org/downloads/). Follow the installation instructions given by the installer. Make sure you add python to your system path environment variable via the option displayed in this picture.

![python installer](images/python_installer.png)



Open a console, navigate to your project folder and execute the command `python -m http.server`(For python versions below python 3 the command is `python -m SimpleHTTPServer`). Now navigate to the index.html.


## Differences between Cucumber and Selenide?
