We added logging support via [[Simple Logging Facade for Java (SLF4J)|https://www.slf4j.org/]]. Doing so everybody is able to configure a logging framework.

In the [[Neodymium-example|https://github.com/Xceptance/neodymium-example]] we demonstrate how to use [[Apache Log4j 2|https://logging.apache.org/log4j/2.x/]] as a logging framework.

## Setup
1. Add a Logger of your choice to your `pom.xml`
   ```xml
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-slf4j-impl</artifactId>
        <version>2.10.0</version>
        <scope>test</scope>
    </dependency>
   ```

   If you don't want to use logging and don't want to be bothered about it on the console you can add a no operation implementation of the logger.
   ```xml
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-nop</artifactId>
        <version>1.7.25</version>
        <scope>test</scope>
    </dependency>
   ```

2. Add a configuration 
   * Log4j 2 requires a configuration this can be done in [[various ways|https://logging.apache.org/log4j/2.x/manual/configuration.html]]. 
   * We added a demo config `src/test/resources/log4j2.properties`.
   * Pitfall: Make sure that the `properties.projectPath` within the properties file is matching you project structure.

## Usage
//TODO: link for RegisterTest doesn't exist
In the [[RegisterTest|https://github.com/Xceptance/neodymium-example/blob/master/src/test/java/posters/neodymium/tests/smoke/RegisterTest.java]] test case we demonstrate how to extend the functionality of the step method to set up specific actions for [[Allure reports]] to enrich your console output throughout the test.
