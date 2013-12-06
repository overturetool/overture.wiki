This page is a quick guide on how to use the overture test framework. The framework is quite idiosyncratic for a variety of reasons but once you get the hang of it, it can be quite useful.  The test framework is in `core/testframework`. Have a look around if you have any questions.  

We plan to develop a new one but until then this should help.


Setting up a test suite
--
Overture follows the Maven project structure so tests need to be in the same
project as the code they are testing.

The test code goes under `src/test/java/` and the test resources (input and
result files) go under `src/testresources/`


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
    String root = "\\src\\test\\resources\\<yourtestfolder>";
    path to test resources ";
    TestSuite test = createTestCompleteFile(name, root, MyTestCase.class, "");
    return test;
    }
}
```

Now all you need are some test inputs. These normally take the form of VDM files. Place them under `src/test/resources/`. The suite will automatically go through the root folder (and subfolder) you set and use any files in it as test inputs.  Files with the `.RESULT` extension are used to store test results.  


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


Expanding a test suite
--
Once a test suite is up an running, you may simply want to expand its coverage by adding more inputs to it. This is very easy. Simply go to that suite's relevant resource folder and create additional VDM files there.
For reference, here are the main resource folders for the type checker, interpreter and POG modules. These three 
use the test framework the most.
* `src/test/resources/classes` for VDMpp files 
* `src/test/resources/classesRT` for VDM-RT files
* `src/test/resources/expressions` for files with plain VDM expressions (TC and interpreter only)
* `src/test/resources/modules` for VDM-SL files




