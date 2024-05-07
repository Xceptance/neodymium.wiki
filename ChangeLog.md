##Version 5.0

- Feature: Browser preferences set in global configuration: Chrome & FF
- Feature: Support jUnit5: ??

- Update: Snakeyaml 2.0 : Unsafe deserialization vulnerability in SnakeYaml (CVE-2022-1471)
- Update: Selenium 4/Selenide 7

- Improvement: @WIP- Annotation: Makes it possible to run a single test
- Improvement: Timing settings in long-format: common standard 
- improvement: Configure standard download folder
- Improvement: Filter test Execution: use regex for class name, method name and data set id to filter testcase execution
- Improvement: Locale Check: checks for given locale matching a given list

- Deprecated: Opera and PhantomJS driver no longer supported: removed due to Selenium 4 update, which no longer supports these driver


##Version 4.1.5

As the previous Snakeyaml version (1.31) has some vulnerabilities that were fixed with the 1.33 version, we updated the dependency to make the library more secure.

Updates:
- Snakeyaml 1.33

##Version 4.1.4

After Apache Common Text released a new version (1.10.0), we decided to update the dependency to prevent any attack scenarios from that side. We also updated some other tools to stay up-to-date.

Updates:
- Apache Commons Text 1.10.0
- Apache Log4j dependencies 2.17.1
- Apache Commons Lang 3.12.0
- Snakeyaml 1.31

##Version 4.1.2

After Log4j released a new version (2.16.0), we decided to update the dependency to prevent any attack scenarios from that side. We also updated some other tools to stay up-to-date.

Updates:
- Apache Log4j dependencies 2.16.0
- Apache Commons CSV 1.9.0
- Apache Commons Lang 3.12.0
- Browserup 2.1.2
- Jayway Jsonpath 2.6.0
- JUnit 4.13.2
- Slf4j API 1.7.32
- Snakeyaml 1.29

##Version 4.1.1

Security release
Even though the standard usage of Neodymium itself doesn't provide an easy/useful attack scenario for the log4j issue (https://nvd.nist.gov/vuln/detail/CVE-2021-44228), we would like to encourage all our users to update the Neodymium dependency as soon as possible to avoid any further risks.

Updates:
- Apache Log4j dependencies 2.15.0


##TODO copy all past release notes!
