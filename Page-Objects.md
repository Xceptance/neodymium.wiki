Page objects are a pattern that describes how to wrap functionality of a web page. Page objects simplify web pages to simple objects and reduce the amount of duplicated code. In order to reuse once written code even more we introduce the concept of components to implement functionality that is shared between different pages at on place.

### Table of Content
* [[Introduction|Page-Objects#Introduction]]
* [[Components|Page-Objects#components]]

## Introduction
Page objects are described at different places e.g. [[Selenium PageObjects|https://github.com/SeleniumHQ/selenium/wiki/PageObjects]] or [[Martin Fowler PageObject| https://martinfowler.com/bliki/PageObject.html]]. Since we use Selenide for scripting we also use their way of handling them [[Selenide Page Objects|http://selenide.org/documentation/page-objects.html]].

Page Objects objectives:
* be stateless
* act as API to wrap the functionality of the web page
* prevent code duplication
* hide the selectors from the test cases

## Components
A lot of pages of a web site share elements with the same functionality e.g. a search field, a mini cart, a navigation or a user menu. In fact are those elements products of one implementation in a normal web development environment. So why should we duplicate our code to interact with those for each page object? We wanted to use a concept that follows the same objectives as page objects. We thought about it and came up with components. 

They help to separate code into maintainable amounts since most of the components have a small set of interactions. We use them to build different kinds of basic page objects that share mostly the same functionality and differ only in their site specific code. For instance a search result page, a product list page and a product page share the same header and footer and differ in the main content. So we implement the header and the footer as components that can be used within the pages while the page object classes just implement the interactions and validation of their specific content.

## Best practices
You can use `SelenideElement`s to keep your page objects and components stateless and maintain your CSS selectors at the same time.
```
public class MiniCart extends AbstractComponent
{
    private SelenideElement headerCart = $("#headerCartOverview");

    private final static String miniCartSelector = "#miniCartMenu";

    private SelenideElement miniCart = $(miniCartSelector);

    private SelenideElement subOrderPrice = $(miniCartSelector + " .subOrderPrice");
``` 
The definition of the elements doesn't lead to an instant lookup since the function `$(SELECTOR);` is implemented in a lazy manner. But keep in mind that every method call on the `SelenideElement` leads to the validation.
Therefor you should not chain (e.g. `$().find()`) them when you define your class field. A solution to this matter could be a String to keep the selector that is part of both elements defined at only one place. 
