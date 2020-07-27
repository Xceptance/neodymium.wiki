# Xmailr Plugin

Temporary mail is one of the most needed external services in UI test automation. Exactly for these purposes [Xcmailr](https://xcmailr.xceptance.de/?lang=de) was created.
To make communication with the temporary mail server easier Xcmailr provides [REST API](https://github.com/Xceptance/XCMailr#api).
But using a REST API within test script not always convenient. That's why the Xcmailr-Plugin was developed. This plugin adopts sending HTTP requests for you.

### Getting Started

First of all, you will need to add this plugin as a dependency in your maven project.
To have the most up-to-date information about how to do this, please see the instructions 
below [the plugin project](https://github.com/Xceptance/neodymium-plugin-xcmailr) itself.

As the dependency is included, it's time to configure plugin using `config/xcmailr.properties` file.
Analog to [`neodymium.properties`](https://github.com/Xceptance/neodymium-library/wiki/Neodymium-configuration-properties),
the configurations in `config/xcmailr.properties` can be overwritten with once from `config/dev-xcmailr.properties`.

### API Token

to receive this token you need:

* an account on [Xcmailr](https://xcmailr.xceptance.de/?lang=de)
* to go to Edit Profile tab and scroll until title "API Token"
* to click "Generate new token"

### Xcmailr properties

In the table below you can see all available properties to configure Xcmailr Plugin. In case you need to change them for the current test,
you can use XcmailrApi.getConfiguration().

| Property 				    		   | Default value   				| Description 								 													|
| -------------------------------------| -------------------------------|-----------------------------------------------------------------------------------------------|
|`xcmailr.url`   		   			   |  https://xcmailr.xceptance.de  | URL to access both xcmailr server and xcmailr website (influences all API methods)			|
|`xcmailr.apiToken`    		   		   | 	            - 				| individual API token to access personal temporary mails (required to execute all API methods)|
|`xcmailr.temporaryMailValidMinutes`   |            15 minutes		 	| period during which the created temporary email should be active  							|
|`xcmailr.maximumWaitingMinutes`	   |            10 minutes		 	| amount of time to wait for an email to be received by the temporary mail address 				|
|`xcmailr.pollingIntervalSeconds`      |            30 seconds		 	| option to define how often should the temporary mail be checked for new emails     			|

### API

In order to create new temporary mail, you should use `XcMailrApi.createTemporaryEmail(tempEmail)`.

If you already have a temporary mail address in the xcmailr account, you can query emails by their subject.
To do this you need to call `XcMailrApi.retrieveLastEmailBySubject(tempEmail, subject)`
This method will return the server response, which is an Json array in String format.
This array contains the Json object with all information about last received message with this subject

To get text or html content from this response you can use:

* `XcMailrHelper.getFirstMailsTextContent(response)`to get text content
* `XcMailrHelper.getFirstMailsHtmlContent(response)`to get html content

To view html content in the browser please call `XcMailrHelper.openHtmlContentWithCurrentWebDriver(textHtml)`

Analog to the above described `XcMailrApi.retrieveLastEmailBySubject(tempEmail, subject)`,
it's possible to query emails by a sender using method `XcMailrApi.retrieveLastEmailBySender(tempEmail, sender)`

To select an e-mail by any other property (like sender, subject, text content and html content) or combination of properties and
to define response format (html/json/header) use `XcMailrApi.fetchEmails(email, from, subject, textContent, htmlContent, format,lastMatch)`

Use the `lastMatch` parameter of the method above to communicate, if you want to receive all matching e-mails (set value to `false`) or only the last one (set value to `true`) 









