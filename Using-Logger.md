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
          logger.info ("HelloWorld");
       }
 
       @AfterClass
       public static void clean ()
       {
          logger.info ("Clean");
       }
    }