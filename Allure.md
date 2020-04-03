[[Allure|https://github.com/allure-framework/allure2]] is a test report tool that creates a nifty HTML report from test execution results. Allure also brings some Java programming features that allows you to define test steps and add parameters and attachments that can enhance the created report. See the [[Allure documentation|https://docs.qameta.io/allure]] for more details.

[[images/allure_demo_report_overview.png|alt=allure_report_example]]
Check out their [[demo report|https://demo.qameta.io/allure/]]

Reports are generated via Maven command `mvn clean test allure:report` which will clean the project, execute tests and finally generate the report from test results. Since Allure writes their own test results besides the JUnit results, the tool needs to be integrated into test cycle. Maven Surefire is a Maven plugin which covers the unit test phase during the build lifecycle. Please add the following configuration to your pom.xml in order to get Allure reports working. 

```xml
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
        <plugin>
            <groupId>io.qameta.allure</groupId>
            <artifactId>allure-maven</artifactId>
            <version>2.9</version>
            <configuration>
                <reportVersion>2.4.1</reportVersion>
            </configuration>
        </plugin>
    </plugins>
</build>
``` 

### Steps
Defining steps
 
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
	// do stuff
	
	step("second step");
	// do stuff
}

@Step("\"{stepName}\" step")
public void step(String stepName)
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
public class RegisteredOrderTest extends AbstractTest
{
}
```

Furthermore, you can add general, issue and test management system (TMS) links via annotation that will that will appear in your test report. 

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