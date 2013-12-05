This page is a quick guide on how to use the overture test framework (`testframework` module). The framework is quite idiosyncratic for a variety of reasons but once you get the hang of it, it can be quite useful.

We plan to develop a new one but until then this should help.

Setting up a test suite
--
Start out by creating a test case class: 

```java
MyTestCase extends ResultTesCase<MyResultType>
```

You must then implement some methods for this class:

```java
test()
protected abstract boolean assertEqualResults(R expected, R actual)
protected abstract File createResultFile(String filename)
protected abstract File getResultFile(String filename)
void encondeResult(MyResultType result, Document doc, Element resultElement)
T decodeResult(Node node)
```

Then create a test suite:

```java
public class MyTestSuite extends BaseTestSuite {

    public static Test suite() throws IllegalArgumentException, SecurityException, InstantiationException, 
        IllegalAccessException, InvocationTargetException, NoSuchMethodException, IOException 
    {
    LexLocation.absoluteToStringLocation = false;
    String name = "My Test Suite ";
    String root = "path to test resources ";
    TestSuite test = createTestCompleteFile(name, root, MyTestCase.class, "");
    return test;
    }
}
```





Running the tests
--
The framework is based on JUnit 3. You can either run it from Eclipse as any other test (`Run As > JUnit Test`). Or you can run it with Maven - simply `cd` to the module folder and invoke `mvn test`.



Updating results
--
Test results are automatically generated and maintained by the framework. When you run the tests, you can either compare them to existing result files or generate new ones. To update results, simply add the following line to the `suite()` method:

```java
   org.overture.test.framework.Properties.recordTestResults=true;
```

Then run the tests (`mvn test`). The test output for that suite will overwrite the old results. Remember to set the property back to false (or simply remove the line).

