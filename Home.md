**Note:** Under construction!
***


# Introduction
JReportNG is Java library used to create an integrated HTML test report for test cases written in TestNG. The report shall integrate the following 
* Overview page
* ReportNG HTML report
* Test logs for each test class structured like Javadocs.

# Report Navigation
## Overiview
The overview page provides an overall summary of test execution. The environment details as obtained from the JVM are also captured.
![Overview](https://github.com/cafeduke/jreportng/blob/master/doc/images/Overview.jpg)

## Report
The report link navigates to the report page as created by [ReportNG](http://reportng.uncommons.org/) library for TestNG.
![Report](https://github.com/cafeduke/jreportng/blob/master/doc/images/Report.jpg)

## Log
The log link navigates to test logs page. The test logs are structured like Javadocs. The desired test log can be viewed by clicking the corresponding package and class similar to Javadocs.
![Log](https://github.com/cafeduke/jreportng/blob/master/doc/images/Log.jpg)
