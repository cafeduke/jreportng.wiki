# Instance Logger

A simple TestNG test case shall extend `com.github.cafeduke.jreportng.AbstractTestCase` and thats it! The logger object is instantiated by the base class and is available for the derived class.

    import org.testng.annotations.*;
    import com.github.cafeduke.jreportng.AbstractTestCase;
    
    public class InstanceLoggerTest extends AbstractTestCase
    {       
       @BeforeClass
       public static void setup ()
       {
          logger.info ("Setup");
       }

       @Test
       public void testA ()
       {
          logger.info ("Test A");
       }
 
       @AfterClass
       public static void clean ()
       {
          logger.info ("Clean");
       }
    }

# Static Logger
We can use static logger in case our configuration methods like @BeforeClass is static. A static logger is injected as follows.
    import java.util.logging.*;
    import org.testng.annotations.*;
    import com.github.cafeduke.jreportng.AbstractTestCase;
    import com.github.cafeduke.jreportng.JReportLogger;
    
    public class StaticLoggerInjectionTest extends AbstractTestCase
    {   
       @JReportLogger
       public static Logger logger;
       
       @BeforeClass
       public static void setup ()
       {
          logger.info("Setup");
       }
       
       @Test
       public void testP ()
       {
          logger.info("Test P");
       }
       
       @AfterClass
       public static void clean()
       {
          logger.info("Clean");
       }
    }
