Neodymium extends a JUnit4 test runner to implement the `NeodymiumRunner`. The `NeodymiumRunner` is used to provide our features like test data handling, multi browser support and the consequential test multiplication. On this site we give some insights on how this works when using Neodymium.

## How to use it
The `NeodymiumRunner` can be used easily by annotating the test case class. Please see example below:

```Java
@RunWith(NeodymiumRunner.class)
public class DemoTest
{
    @Test
    public void ensureFunctionality()
    {
        // add test code
    }
}
```
### Supported annotations
With Neodymium a test case can be executed with different test data sets and thus *Data Driven Testing* is possible. Furthermore, Neodymium offers support to run the test cases along to the data sets in different browsers. This is what we call the Neodymium multi browser support. This features can be combined with each other. While the multi browser support is activated by annotating classes or methods is the data set usage already active when a matching data file exists. Please follow the links below for more details on the topics.

#### Multi browser
* `@Browser`
* `@RandomBrowser`
* `@SuppressBrowser`

Please check the [[Multi browser support]] page for detailed information.

#### Test data
* `@DataSet`
* `@SuppressDataSet`
* `@DataFile`

Please check the [[Test data provider]] page for detailed information.

## Test execution order for particular test
In general the test execution order of JUnit > 4.11 applies. More info [here](https://github.com/junit-team/junit4/wiki/Test-execution-order). This means by default there is no fixed order within the methods annotated with `@Test`.
The test methods are retrieved as unordered list but while computing the test multiplication for test data sets and browsers they are added as complete sets (cross product of method, browsers and test data sets) for each method that is effected by Neodymium's annotations (see above). JUnit's method ordering is applied first. The order of the used browsers is the same as stated within the test. The data sets are executed in the order they are listed within the data file or as specified by using the `@DataSet` annotation. The browsers are applied before the data sets.

As stated above, JUnit does not execute the computed test methods in any particular order. For cases where a fix and predictable execution order is desired/required, JUnit's `FixMethodOrder` annotation can be used for Neodymium tests as well (see example below).

###Example
Given the following test class and let's assume we execute it with a data file containing 3 data sets:

```Java
@RunWith(NeodymiumRunner.class)
@Browser("Chrome_1024x768")
@Browser("Firefox_1024x768")
@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class OrderDemoTest
{
    @Test
    public void testC()
    {
        System.out.println("testC with browser: '" + Neodymium.getBrowserProfileName() + "' and data set: '" + Neodymium.dataValue("testId") + "'.");
    }

    @Test
    // this overwrites the order of the data file
    @DataSet(id = "dataSet3")
    @DataSet(id = "dataSet2")
    @DataSet(id = "dataSet1")
    public void testB()
    {
        System.out.println("testB with browser: '" + Neodymium.getBrowserProfileName() + "' and data set: '" + Neodymium.dataValue("testId") + "'.");
    }

    @Test
    // this overwrites the order of the test class
    @Browser("Firefox_1024x768")
    @Browser("Chrome_1024x768")
    public void testA()
    {
        System.out.println("testA with browser: '" + Neodymium.getBrowserProfileName() + "' and data set: '" + Neodymium.dataValue("testId") + "'.");
    }
}
```

The console output of the code above would then look like this:
```
testA with browser: 'Firefox_1024x768' and data set: 'dataSet1'.
testA with browser: 'Firefox_1024x768' and data set: 'dataSet2'.
testA with browser: 'Firefox_1024x768' and data set: 'dataSet3'.
testA with browser: 'Chrome_1024x768' and data set: 'dataSet1'.
testA with browser: 'Chrome_1024x768' and data set: 'dataSet2'.
testA with browser: 'Chrome_1024x768' and data set: 'dataSet3'.
testB with browser: 'Chrome_1024x768' and data set: 'dataSet3'.
testB with browser: 'Chrome_1024x768' and data set: 'dataSet2'.
testB with browser: 'Chrome_1024x768' and data set: 'dataSet1'.
testB with browser: 'Firefox_1024x768' and data set: 'dataSet3'.
testB with browser: 'Firefox_1024x768' and data set: 'dataSet2'.
testB with browser: 'Firefox_1024x768' and data set: 'dataSet1'.
testC with browser: 'Chrome_1024x768' and data set: 'dataSet1'.
testC with browser: 'Chrome_1024x768' and data set: 'dataSet2'.
testC with browser: 'Chrome_1024x768' and data set: 'dataSet3'.
testC with browser: 'Firefox_1024x768' and data set: 'dataSet1'.
testC with browser: 'Firefox_1024x768' and data set: 'dataSet2'.
testC with browser: 'Firefox_1024x768' and data set: 'dataSet3'.
```

## Test execution order for the whole project
Neodymium and its example projects use Maven as execution environment. For test executions we use the *Apache Maven Surefire* plugin.
By default there is also no particular order for the execution of the test case classes. But you can specify the order by adding the `runOrder` parameter to the Surefire configuration within the `pom.xml` file. Please check the [official documentation](http://maven.apache.org/surefire/maven-surefire-plugin/test-mojo.html#runOrder) for more details.

## Aggregating tests in suites
Neodymium also offers an option to create so called suites of test. To do so you need to create a separate class for each suite and annotate it like following: 

```Java
@RunWith(Suite.class)
@Suite.SuiteClasses(
    {
      RegisterFromUserMenuTest.class, RegisterTest.class, LoginTest.class,
    })
public class UserTestSuite
{
}
```
as you can see on the example, the suite class should be annotated with `@RunWith(Suite.class)` and `@Suite.SuiteClasses()`, the latter one should contain the test, which belong to the suite. All the tests in suite should be configured like average Neodymium tests, meaning to contain `@RunWith(NeodymiumRunner.class)` and browser configurations. Please make sure you excluded all in the suite mentioned tests from execution configurations to avoid this tests to run twice.

As there is no parallelization for the tests in suite, you can use this option to avoid some collision in test run. Although this approach might be very handy, be careful with misusing this option, as it can increase the test execution time. This option might also be useful in case some of your tests need the same setup or cleanup. Please pay attention to the fact, that at the time when the methods annotated with `@BeforeClass` or `@AfterClass`, there is no browser and test data configuration available

```Java
@RunWith(Suite.class)
@Suite.SuiteClasses(
    {
      RegisterFromUserMenuTest.class, RegisterTest.class, LoginTest.class,
    })
public class UserTestSuite
{
    @BeforeClass
    public static void before()
    {
        System.out.println("before all tests in suite");
    }
    
    @AfterClass
    public static void after()
    {
        System.out.println("after all tests in suite");
    }
}
```
## Aggregating tests in categories
To group the tests you can also use the `@Category` annotation. This option is more flexible than suite grouping but doesn't allow to execute code before or after the whole test group.
First you need to create a category, which is represented by a marker interface. So, to create category for slow tests create the following interface:
```Java
 public interface SlowTests {
 }
```
Now you can use this interface to group tests in categories. Unlike the test suite grouping, where you had to mention all the suite tests in the `~TestSuite` class, here you just need to annotate the tests from the category with `@Category(SlowTests.class)`.
High flexibility level of this annotation allows you to mark single test method as a belonging to the category. The annotation is also inheritable, so in case the classes from the same category have mutual super class, you can simply annotate the latter one and avoid redundant code repetition.
It's also possible to make a test method or class belong to multiple categories with following annotation `@Category({SlowTests.class, FastTests.class})`. In the example below you can see all the possible ways for tests categorization:
```Java
 @Category(TestsWithFailures.class)
 public class A {
     @Test
     public void a() {
         fail();
     }

     @Category(SlowTests.class)
     @Test
     public void b() {
     }

     @Category({FastTests.class, SmokeTests.class})
     @Test
     public void c() {
     }
 }
```

After you categorized the tests, you can operate with category name instead of enumeration of test names. You can operate categories with `maven-surefire-plugin` or `JUnit` depending on what you need.
For manipulation with maven use  `<groups>` and `<excludedGroups>` tags. With maven you can configure some special execution settings for categories.
In the example below you can see how to configure `maven-surefire-plugin` to run the tests from some categories in non-parallel mode.

```Xml
        <executions>
          <execution>
            <id>run-tests-parallel</id>
            <phase>test</phase>
            <goals>
              <goal>test</goal>
            </goals>
            <configuration>
              <forkCount>${surefire.forkCount}</forkCount>
              <excludedGroups>com.xceptance.xtc.uitests.utils.junit.NotParallel</excludedGroups>
              <skipTests>false</skipTests>
             </configuration>
          </execution>
          <execution>
            <id>run-tests-serial</id>
            <phase>test</phase>
            <goals>
              <goal>test</goal>
            </goals>
            <configuration>
              <forkCount>1</forkCount>
              <groups>com.xceptance.xtc.uitests.utils.junit.NotParallel</groups>
              <skipTests>false</skipTests>
            </configuration>
          </execution>
        </executions>
```
For JUnit manipulations you can use `@IncludeCategory` and `@ExcludeCategory` annotations. Using these annotations you can include or exclude categories in test suites like in the example below:

```Java
 @RunWith(Categories.class)
 @IncludeCategory({FastTests.class, SmokeTests.class})
 @SuiteClasses({A.class, B.class})
 public static class FastOrSmokeTestSuite {
     // Will run A.c and B.d, but not A.b because it is not any of FastTests or SmokeTests
 }
```


