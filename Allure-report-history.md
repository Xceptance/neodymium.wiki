Allure reports can have a trend graph that indicates test execution results over the past iterations. 

[[images/allure_report_trend.png|alt=Trend example]]

In order to get the graph created during `allure:report` you need to provide the result (history) files of the previous test executions. To accomplish that in an easy way we provide a script in example and template project that does the necessary file copy actions. For Linux/MacOS you need to run `testAndBuildReport.sh`. For Microsoft Windows os you need to run `testAndBuildReport.bat`.
These scripts copy the required files to their destination and run maven afterwards (`mvn test allure:report` to be precise)  