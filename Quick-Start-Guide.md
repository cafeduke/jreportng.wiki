A quick start guide to setup ReportNG in your Maven project.

# Add dependencies to POM
    <dependencies>
       <dependency>
          <groupId>org.testng</groupId>
          <artifactId>testng</artifactId>
          <version>6.11</version>
          <scope>compile</scope>
       </dependency>

       <dependency>
          <groupId>com.github.cafeduke</groupId>
          <artifactId>jreportng</artifactId>
          <version>1.1</version>
          <scope>compile</scope>
       </dependency>
    </dependencies>

# Configure maven-surefire-plugin
Replace `com.mydomain` with your domain.  
Replace `path/to/my/testng/Suite.xml` with path to [TestNG suite](http://testng.org/doc/documentation-main.html#testng-xml). Path is relative to your project home.  

    <plugin>
       <groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-surefire-plugin</artifactId>
       <version>2.20</version>

       <configuration>

          <reportsDirectory>target/jreportng</reportsDirectory>

          <systemPropertyVariables>
             <jreport.org.prefix>com.mydomain</jreport.org.prefix>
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

# Add a test case
    import org.testng.annotations.*;
    import com.github.cafeduke.jreportng.AbstractTestCase;
    
    public class HelloWorldTest extends AbstractTestCase
    {       
       @Test
       public void testA ()
       {
          logger.info ("HelloWorld");
       } 
    }