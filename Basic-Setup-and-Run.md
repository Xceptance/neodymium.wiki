This page collects some basic setup requirements to execute Neodymium tests. There are different ways how to setup a Neodymium test execution environment. The **Setup Neodymium** section gives an overview and more details you might have to consider.

The part **Run Neodymium** talks about different approaches to run test cases in your Neodymium test automation project. There are also different ways where you can select the one fitting best for your test automation.

# Setup Neodymium
Of cource you already read about the [[Neodymium-Template|https://github.com/Xceptance/neodymium-template]] project. This is a good point to start with. But even if you downloaded and put it into your preferred local machine developer location it may not execute anything. Therefore you need to perform some **Basic Setup**. 

When the basic setup is complete it is up to your test automation project to specifiy which browsers you want to run the tests against. Neodymium offers a [[Multi browser support]]. Also all necessary browsers must be installed on the machine that runs the tests. If you plan to run tests not in locally installed browsers you may consider to run Neodymium with a Selenium Grid.
Have a look at the [[config/browser.properties|https://github.com/Xceptance/neodymium-library/blob/master/config/browser.properties]] configuration file to see how the browser configuration is managed within Neodymium. Between Neodymium and Browser the Webdriver is acting. The Webdriver makes it possible to control the different browsers, to make them do what the test ware says. This being explained you need to prepare your test execution environment with the test automation **Project Specific Setup**.

## Basic Setup
First of all, Neodymium is Java based software **and** it also uses the [[Apache Maven|https://maven.apache.org/]] framework. Both need to be installed and configured correctly to work together before you may execute a Neodymium test case.

1. Install Java
Okay, but now the setup already depends on the system you may want to run Neodymium on. Check if you can get Java run whereever you may want to run the test cases from. At the end of the Java installation we recommend to check if it is working correctly using the command `java -version`. It should output the Java version information and may contain `openjdk version "11.0.3"`. Then you are done with this step.
**Note** Since Neodymium-4.0.0 it needs to have a Java-11 runtime environment. Please check also to not break other Java based application dependencies on the selected system. You may have to decide to stick on Neodymium-3.6.0, which requires Java-8.

1. Install Maven
As already said, Neodymium requires also Maven to run. Maven already needs to have Java which is assumed to be in place now. Also the Maven installation depends on the system you are on. As of now Neodymium works with Maven-3.6.3. Check therefore if your system already provides an appropriate installation method for Maven. If you run a Windows box you have to install it manually like this:
    1. Download `apache-maven-*-bin.zip` from [[Maven|https://maven.apache.org/download.cgi]]
    1. Unpack it to where you like to have it installed. Maven unpacks to a new directory e.g. apache-maven-3.6.x/ where sub directories like bin/ and lib/ can be found.
    1. Open "Edit the system environment variables" at Windows, then add a new System variable `MAVEN_HOME` pointing to the directory apache-maven-3.6.x/ as unpacked in the step before. Then edit the Path System variable and add `;%MAVEN_HOME%\bin` at the end. Do not forget the semicolon separator.

    You're done with the Maven installation if the command `mvn -version` says something like `Apache Maven 3 .. Maven home .. Java version 11 ..`.

### Docker
Using a [[Docker|https://www.docker.com/]] environment the basic setup for Neodymium is already complete in the Docker image `maven:3.6.3-jdk-11` available from [[Docker Hub|https://hub.docker.com/]]. You may then run Neodymium in a dockered Debian based system where Java as well as Maven are already in place. Currently we do not provide a Neodymium Docker image.

## Project Specific Setup
The test automation project specific Neodymium setup starts with some decisions to be made. One may answer these questions:
- Do you need to execute your tests in browsers on the local (test developer) machine?
  - Yes: Okay, then go ahead with **Prepare Local Test Execution**.
  - No: Then you'll see the test results in the output and report, but not the locally driven browser.
- Do you aim to execute your tests in browsers provided on demand by an external service?
  - Yes: Okay, you may have a look on how to manage this with Neodymium and check out **Prepare External Test Execution**.
  - No: Then Neodymium offers another way.
- Do you like to execute the tests on remotely installed browsers and Neodymium acting in the middle driving the test execution?
  - Yes: Okay, please have a look at **Prepare Remote Test Execution**.
  - No: Let's see what Neodymium offers in the future.

You may also mix up all these test execution types using Neodymium and there is no programatic limit in Neodymium. You'll also be able to control where your tests should run via command line when starting a Neodymium test run with help of the Neodymium browser configuration. But this is later subject of the **Control Test Execution** section.

### Prepare Local Test Execution
At least the Test Developer in the most cases needs to have to prepare his local machine for test execution in locally installed browsers. This way the browser can be observed when running the test cases and this eases investigations needed everywhere in the test development tasks. Browsers can also be configured to run headless. You might have already seen this in the `config/browser.properties`. During headless test execution runs you can continue using your Desktop and watch the test result at the end of the run.

For local test execution the browsers as well as the respective Webdrivers need to be installed on the local machine. To avoid conflicts in the test execution runs we recommend to install the appropriate Webdriver version for the installed browser. There is already a separate Howto for this, see [[How to set up a WebDriver]].

Neodymium uses Webdrivers and browsers as configured in `config/neodymium.properties`. Adjust these configurations according to your local installation paths. Then you are technically done. You may now start to declare browsers along with their properties at `config/browser.properties` and annotate them to the test cases as shown in [[Multi browser support]] code snippets. Try to run such test case with `mvn clean test` and watch the output and the browser starting up doing test case steps.

### Prepare External Test Execution
If tests should be executed on devices you do not alwasys have available (Mobile), then this approach is often used in test automation projects. Such projects can use an external service that provides all these special devices and the test result along with a video showing the test execution comes back. Neodymium-4.0.0 works with SauceLabs and TestingBot.

To configure the external test execution in Neodymium, we provide a separete Howto [[Test Environments]]. There you find all needed configurations and preconditions.

### Prepare Remote Test Execution
Latest if your local machine can not support all browsers to be tested you will find the approach to execute tests remotely on other machines usefull. One may setup several virtual machines hosting a certain browser along with the respective Webdriver of course (see Prepare Local Test Execution section). Each remote machine works within a Selenium Grid as a *Selenium Grid Node* and may support several browsers within the grid. The Selenium Grid Node needs to be started with a configuration file, that explains its capabilities when registering to the *Selenium Grid Hub*.

An example Selenium Grid Node configuration may look like this `node-example.config`:
```json
{
  "capabilities":
  [
    {
      "browserName": "internet explorer",
      "version": "11.0",
      "platform": "WIN10",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "MicrosoftEdge",
      "platform": "WIN10",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    }
  ],
  "hub": "http://<Selenium Grid Hub IP>:4444",
  "maxSession": 1,
  "role": "node"
}
```
The Selenium Grid Node can then be started with a command like `java -jar selenium-server-standalone-3.9.1.jar -role node -nodeConfig node-example.config`.

The machine where Neodymium resides is controlling the test execution within the Selenium Grid. Therefore another service must run, the Selenium Grid Hub. In Neodymium you only configure the connection to the Selenium Grid Hub as well as the browsers somewhere available on any of the nodes.

The Selenium Grid Hub can be launched with a command like `java -jar selenium-server-standalone-3.9.1.jar -role hub`. This process gives some output where you can see the node registering and so on.

Here we also provide a separate Howto, see [[Selenium grid]] for a further explanation. I'll find also the Neodymium configuration that is necessary to run tests in browsers within a Selenium Grid.

# Run Neodymium
A precondition to run test cases from within Neodymium is the working setup as descriped above. Then some test cases should be developed and ready to be executed. The question is now: How to run all or certain test cases? How to run all or certain test cases and let's say only a certain dataset? How to run test cases in browsers with a matching resolution or even only in a special browser? The bigger the automated test portfolio grows the more you need to have the need to run only what is needed. This meets test development requirements as well as professional inquiries about the quality of a special functional area where you may want to execute selected test cases only in order to get a quick quality statement. With Neodymium you'll be able to find a solution and this section aims to get some light into this topic.

Neodymium uses the JUnit framework. So, the simplest way would be to say: Run a JUnit test. And this is also the reason, why you can run Neodymium tests in all fashions of running JUnit. The following sections are covering those we know and use frequently in our test automation customer projects. You may chose one or more approches when working with Neodymium.

## Run as JUnit Test
As a test developer you're surly working in the IDE of your choise. Here you might launch one test case by selecting the corresponding Java file and go to *Run as JUnit Test*. The respective menu item can be found somewhere in the context. This is possible and if you do so, then the test case will start with bringing up a browser, doing test steps. The result is then visible in the JUnit view in the IDE, that reports the overall results as well as more or less readable output about the fails, that you might analyse further on.

This is a quick way to run the test case and might also be useable as long as do not want to run only one or more Datasets annotated to this test case. Running as JUnit Test causes also all annotated browsers to run. To limit this you must change the annotated Datasets and browsers in the test ware itself. This means you have to temporary change the code just to execute a test case.

Another point to mention is the test case configuration. Launching a test case via Runs as JUnit always takes the current configuration specified in the test suite. So it is not easy to pass a certain configuration, e.g. the URL for the *system under test* to run against to the test execution run without changing the configuration before. You'd therefore must change the respective configuration manually before launching the test case.

Running test cases from within the IDE using Run as JUnit is more for the test developer who is quite familar with the technical details of the test suite and has access to modify the test ware and its configuration.

## Run Profile Defined Tests
As Neodymium is running JUnit based test cases with Apache Maven it is possible to configure [[Maven Profiles|https://maven.apache.org/guides/introduction/introduction-to-profiles.html]] in the [[Maven POM|https://maven.apache.org/guides/introduction/introduction-to-the-pom.html]] file `pom.xml`. The test execution can then be started related to the Maven Profile `<id>your-profile-id</id>`, where can you define as much as needed.

A Profile Defined Test can be launched with a command like `mvn clean test -P your-profile-id`. This way you can control the run execution parameters. Test cases can be included and excluded and one can maintain lists of test cases to be executed following the instructions from the Maven [[Inclusions and Exclusions of Tests|https://maven.apache.org/surefire/maven-surefire-plugin/examples/inclusion-exclusion.html]] section.

However with this calling method it is *not possible* to run a test case with a certain Dataset or Browser because this can not be selected within the Maven Profile. For instance if a wrote a test case against an localized application that should work for either localization. The used localization may be defained in Datasets of this test case. Then this Profile Defined approch can not control to run a set of test cases where Datasets match a certain localization. This may become a disadvantage when you have to report about let's say: Does the special application function still work in German? Now head over to the next section to also get an idea how to manage this with Neodymium.

## Run Parameterized Tests
The bigger your test portfolio becomes, the longer get the execution durations, the longer you need to get your quality statement in consequence. There is a strong need to have the chance to execute exactly *those* test cases *with these* Datasets against *this* browser with *only these* resoltions for example. With Neodymium you'll be able to manage this in an fairly easy way. Two techniques have their roles doing so. The Maven Surefire and the Multi Dataset and Browser technique implemented in Neodymium.

The Maven Surefire plugin is used in Neodymium and one can pass a run execution parameter that defines a pattern to run the matching test cases (@Test annotated Java classes) and matching Datasets and Browsers (Java class methods). The related Apache Maven documentation can be found in the section [[Running a Single Test|https://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html]].

The second technique you may use to control the test execution is the way Neodymium treats multiple Datasets as well as multiple Browsers. Neodymium checks on startup the annotated Datasets and Browser configurations. Each Dataset can have a `<testId>dataset label</testId>`. It is attached to its test case with `@DataSet(id = "dataset label")`. The dataset label should contain any string for the selection. These can be e.g. localization, language or any other key word, that might help to select the test case Dataset. Here is an suggestion about this out of a Webshop test automation project: `DE/de_DE/yellow product with invoice`. Additionally it is a good idea in terms of Browser and resolution selection to define Browser configuration in Neodymium, that contain the Browser name like Chrome, Firefox, Edge as well as the configured resolution like 1920x1080, 1024x768 because this enables the parameterized selection on test execution.

Neodymium internally extends the test case class method name for the Datasets and Browser configurations that are annotated to the test case class and/or test case class method. In the result each test expands to
```xml
  <test class>.<test class method> :: <testId dataset label> <dataset number> / <dataset total amount> :: <browser configuration label>
```

... to be continued
