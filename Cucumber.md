[[Cucumber|https://github.com/cucumber/cucumber]] is a Behavior-Driven Development(BDD) framework.

### Table of Contents
* [[Introduction|Cucumber#introduction]]
* [[Clean up steps in Cucumber|Cucumber#clean-up-steps-in-cucumber]]

## Introduction
BDD is a technique in agile software development to achieve a close collaboration between the quality assurance and the business analysis parts of the team. The team focuses on the targets of the stakeholders.
The user stories are written in a natural language that follows a known structure and utilizes certain keywords to provide some kind of API that can be used by the developers later on to implement the test automation.

Cucumber itself is a popular BDD framework that provides some structural elements to organize the test and uses Gherkin as set of keywords to differentiate the different steps. 

### Structural elements:
* **_Feature_** is equivalent to a JUnit test class 
* **_Scenario Outline_** is matching a JUnit test method
* **_Background_** could be seen as a JUnit @Before annotated method to set up the environment for each test method in the same way
* **_Examples_** is used to set up test data for a Scenario

### Keywords:
It is good to know that the keywords are just used to build up a more natural language but the implementation it self doesn't differentiate between. This means you could use the And keyword all the time an it wouldn't make a difference for the execution of the script.
* **_Given_** mostly the start of a scenario, but can be used for prerequisites
* **_When_** a start to describe the interaction with the page
* **_Then_** the keyword to bring up validation phrases
* **_And_** is used to chain all kinds of phrases
* **_But_** can be used to start and chain any kind of negative phrases

### Example
The following example show some basic structure of a test case and demonstrates the usage of the keywords.
```
Feature: Browse

Scenario Outline: Browsing the catalog
  Given The browser "<browser>" is open
  And I am on the homepage of the Posters shop

  When I hover over "<categoryName>" and click on "<subCategoryName>"
  Then I want to be on a category page and see the "<subCategoryName>" as headline
  
  When I click on the product "<productName>"
  Then I want to be on a product detail page and see the "<productName>" as headline

  Examples:
    | browser         | categoryName    | subCategoryName | productName       |
    | Chrome_1024x768 | World of Nature | Animals         | Grizzly Bear      |
    | Chrome_1024x768 | Dining          | Main Dishes     | Tuna Steak        |
    | Chrome_1024x768 | Dining          | Sweets          | Colored Sprinkles |
```

## Clean up steps in Cucumber

### How to use dependency injection to share data between the Cucumber steps
We demonstrate how to share data between steps using [[Cucumber PicoContainer|https://github.com/cucumber/cucumber-jvm/tree/master/picocontainer]]. This technique is uses to implement clean up steps for [[RegisterFromUserMenu.feature|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/features/Register.feature]]

1. Add Cucumber PicoContainer to  to your project
```xml
<dependency>
    <groupId>info.cukes</groupId>
    <artifactId>cucumber-picocontainer</artifactId>
    <version>[Should match the Cucumber version of the Neodymium library]</version>
    <scope>test</scope>
</dependency>
```
2. Implement a global storage object that can hold the data that is supposed to be shared. Please see [[GlobalStorage.java|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/dataHelper/GlobalStorage.java]] example.
   * This should ideally be a [[POJO|https://en.wikipedia.org/wiki/Plain_old_Java_object]] that just holds data fields that can be other POJOs.
3. Use dependency injection to set data. Please see [[DataSetup.java|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/dataHelper/DataSetup.java]] example.
   * The `GlobalStorage` is passed in via constructor dependency injection into the setup class.
   * We introduced this extra class in order to avoid messing up your page objects with data set up for cucumber. One reason is that this would be needlessly executed during the Neodymium test. The other reason is that the a second constructor would be needed, since the Selenide page concept relies on a constructer without arguments and this causes more struggle for the page object code.   
4. Use dependency injection to read the data. Please see [[RegisterHooks.java|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/support/RegisterHooks.java]] example.
   * The `GlobalStorage` is passed in via constructor dependency injection into the hook class. 
   * The `@After` annotation registers a hook after a scenario which is tagged with the tag given to the annotation. See [[Cucumber documentation|https://github.com/cucumber/cucumber/wiki/Hooks]] for more information. 

### How to use the scenario name to share data with the clean up steps
This solution is not recommended and you should rely on the dependency injection variant above. Nevertheless we want to explain how it works in case you are not able to use the solution above. 

1. Add the variables to you scenario name. Please see [[Register.feature|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/features/Register.feature]] example.
2. Implement a Regex within the matching hook. Please see [[RegisterHooks.java|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/support/RegisterHooks.java]] example.

The disadvantages of this approach are that the regex gets complicated with every needed parameter. Furthermore the use of parameters within the scenario name will cause an [[error|https://github.com/allure-framework/allure-cucumberjvm/issues/52]] when creating the Allure report at the moment. 