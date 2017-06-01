# Adding maven dependency

      <dependencies>
         <dependency>
            <groupId>com.github.cafeduke</groupId>
            <artifactId>jreportng</artifactId>
            <version>1.2</version>
            <scope>compile</scope>
         </dependency>
      </dependencies>

See [Maven Central - JReportNG](https://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.github.cafeduke%22%20AND%20a%3A%22jreportng%22) for details.

# Configuring maven plugin
## Configuring maven-surefile-plugin
    <plugin>
       <groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-surefire-plugin</artifactId>
       <version>2.20</version>

       <configuration>

          <reportsDirectory>target/jreportng</reportsDirectory>

          <systemPropertyVariables>
             <jreport.org.prefix>com.maga</jreport.org.prefix>
          </systemPropertyVariables>

          <properties>
             <property>
                <name>usedefaultlisteners</name>
                <value>false</value>
             </property>
             <property>
                <name>listener</name>
                <value>com.github.cafeduke.jreportng.TestListener,org.uncommons.reportng.HTMLReporter,org.uncommons.reportng.JUnitXMLReporter</value>
             </property>
          </properties>

          <suiteXmlFiles>
             <suiteXmlFile>src/test/resources/jreportng/Suite.xml</suiteXmlFile>
          </suiteXmlFiles>

       </configuration>
    </plugin>

## Configuring maven-failsafe-plugin
    <plugin>
       <groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-failsafe-plugin</artifactId>
       <version>2.20</version>

       <configuration>
          <reportsDirectory>target/jreportng</reportsDirectory>
          
          <systemPropertyVariables>
             <jreport.org.prefix>com.maga</jreport.org.prefix>
          </systemPropertyVariables>               
          
          <properties>
             <property>
                <name>usedefaultlisteners</name>
                <value>false</value>
             </property>
             <property>
                <name>listener</name> <value>com.github.cafeduke.jreportng.TestListener,org.uncommons.reportng.HTMLReporter,org.uncommons.reportng.JUnitXMLReporter</value>
             </property>
          </properties>
          
          <suiteXmlFiles>
             <suiteXmlFile>src/main/resources/Suite.xml</suiteXmlFile>
          </suiteXmlFiles>               
       </configuration>

       <executions>
          <execution>
             <goals>
                <goal>integration-test</goal>
             </goals>
          </execution>
       </executions>
    </plugin>


Note the following of the configuration

## Maven Plugin Parameters

| Parameter         | Mandatory     | Details |
| ----------------- | ------------- | --------|
| reportsDirectory  | Yes           | Recommended Value is `target/jreportng`. This is the directory in which all JReportNG files shall reside. The value has to be relative to `target` directory. |

## Maven Plugin Properties
Copy the properties under `<properties>...</properties>` block into your `pom.xml`.

| Property Name        | Property Value| Details |
| -------------------- | ------------- | --------|
| usedefaultlisteners  | false         | Instead use listeners provided by [ReportNG](http://reportng.uncommons.org/) |
| listener|com.github.cafeduke.jreportng.TestListener, org.uncommons.reportng.HTMLReporter, org.uncommons.reportng.JUnitXMLReporter|Configure [JReportNG](https://github.com/cafeduke/jreportng/wiki) and [ReportNG](http://reportng.uncommons.org/) listeners.|

## System Properties

### Version 1.2
| Parameter         | Mandatory     | Default Value    | Details |
| ----------------- | ------------- | ---------------- | ------- |
|jreport.title      | No            | Test Report      | Title of the report. |

### Version 1.1
| Parameter         | Mandatory     | Default Value    | Details |
| ----------------- | ------------- | ---------------- | ------- |
|jreport.home       | Well, No      | target/jreportng |The value should be the same as reportsDirectory configuration parameter of the plugin. This enables ReportNG logs and JReportNG logs to reside under the same directory. Otherwise the links shall be broken. |
|jreport.org.prefix | No            | package-root     | The organization prefix that can be removed from being repeated in the HTML logs. For example, for all tests under `com.maga.**/*.java` structure, `com.maga` shall be the org prefix. |
|jreport.log.dateformat | No        | EEE, dd-MMM-yyyy HH:mm:ss.SSS z | A [SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) |
|jreport.loglevel       | No        | FINE | The default [log level](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html) of test logs. |  
 