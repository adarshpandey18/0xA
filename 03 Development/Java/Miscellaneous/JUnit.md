
- JUnit is a framework for **writing** & **running tests** in Java.

- It provides **annotations** and **assertions** that help developers verify that their code behaves as expected.

---

## Testing VS Unit Testing

- ### Testing
  - Broad term covering various methods to verify software functionality.
  - Includes unit tests, integration tests, system tests, acceptance tests, and more.
  - Ensure software works correctly in different scenarios and meets user requirements.  
  
- ### Unit Testing
  - Specific type of testing focused on individual units or components of software.
  - Tests the smallest testable parts like functions, methods, or classes in isolation.
  - Verify the correctness of each unit independently from the rest of the system.

---

## Steps

1. Prepare *(Setup test environment, write test methods)*
2. Provider test inputs.
3. Run the test.
4. Provide the expected output.
5. Report test result

> Every unit test have to be prepared differently for different units and need to provide different input & expected output.  

> In place of manually testing units we can use JUnit we have to provide input & expected output.

---

## Maven for JUnit

### 1. Create Project
![[create_new_project.png]]

### 2. Add Dependency [Maven Repository](https://mvnrepository.com/)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.java-leanring</groupId>
    <artifactId>junit-learning</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.11.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>

```

`<scope> test </scope>`  It is used for testing purpose not for deployment 

### 3. Create Test
**Sample Code :**
```java
public class Calc {
  public int divide(int num1, int num2) {
      return num1 / num2;
    }
}
```

**Test Code :**
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class CalcTest {
    @Test
    public void test() {
        Calc c = new Calc();
        int actualResult = c.divide(10, 5);
        int expectedResult = 2;
        assertEquals(expectedResult, actualResult);
    }
}
```
>Convention for naming test  ClassNameTest for eg : CalcTest
### 4. Run Test
![[test_success.png]]

---
## @Test

- Applied over methods to mark methods as test.
- It is present inside `org.junit.jupiter.api`
- Visibility of `@Test` annoted methods can be `public` `private` or `default`
- Also informs the engine what methods to run.
- The method only checks for failure if not then by default it is success.
> JUnit4 : The test method generated should be `default`.

> JUnit5 : `default` while generation it can be `public` `private` & `protected` 

---
## Assertions
Verification between **expected** and **actual** result.

```mermaid
flowchart LR
    Q{"Expected ==<br/>Actual output?"}
    Q -->|Yes| P["✅ Test case passes"]
    Q -->|No| F["❌ Test case fails"]
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class Q amber
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P green
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class F red
```


---
## Surefire Plugin
When projects goes into CI / CD their build process won't run the test cases so in order to run the whole project we have to integrate surefire.
```xml
<build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.0.0-M5</version>
    </plugin>
  </plugins>
</build>
```


---
## assertEquals()
It is used to check if two values are equal.
```
assertEquals("FirstValue", "SecondValue", "Message");
```

```
  @Test
  void testWithMessage() {
    int expected = 5;
    int actual = 4;
    assertEquals(expected, actual, "Expected value to be 5 but was 4");
  }
```
> Message is only displayed when the test case is failing.
---
## assertArrayEquals()

### Only Successes when : 
  - Actual and expected arrays are equal.
  - Number of elements should match.
  - Elements of array are equal.
  - Order of elements in array


**TEST FAILS**
```java
@Test
void testArray() {
  int[]expected = {1,2,3,4,5};
  int[]actual = {5,4,3,2,1};

  assertArrayEquals(expected, actual);
}
```

**TEST PASSED**
```java
@Test
void testArray() {
  int[]expected = {1,2,3,4,5};
  int[]actual = {5,4,3,2,1};

  Arrays.sort(actual);
  
  assertArrayEquals(expected, actual);
}
```
---
## Testing Performance

**Sample Code :**
```java
public class SortingArray {    
  public int[] sortingArray(int[]array) {
    for(int i = 0; i < 100000000; i++) {
      Arrays.sort(array);
    }
    return array;
  }
}
```

**Test Code :**
```java
public class TestingPerformance {
  @Test
  void sortingArrayTest() {
    SortingArray sa = new SortingArray();
    int[]unsorted = {5,4,3,2,1};
    assertTimeout(Duration.ofMillis(10), ()-> sa.sortingArray(unsorted));
  }
}
```
**Test Case Failed :**
```
org.opentest4j.AssertionFailedError: execution exceeded timeout of 10 ms by 643 ms
  ```
> For JUnit4 `@Test(timeout=10)` is used.

---
## BeforeEach & AfterEach
### @BeforeEach
  Before each Test Case the method will be executed.
### @AfterEach 
  After each Test Case the method will be executed.

**Example :**
```java
public class Annotations {
  @BeforeEach
  void init() {
    System.out.println("Before Each Executed");
  }

  @Test
  void sampleTest1() {
    System.out.println("Test 1");
  }

  @Test
  void sampleTest2() {
    System.out.println("Test 2");
  }
    
  @AfterEach
  void dispose() {
    System.out.println("After Each Statement Executed");
  }
}
```
**Output :**
```
Before Each Executed
Test 1
After Each Statement Executed
Before Each Executed
Test 2
After Each Statement Executed
```
---
## BeforeAll & AfterAll
### @BeforeAll
  It executes only once before all Test Cases executed.
### @AfterAll 
  It executes only once after all Test Cases are executed.

**Example :**
```java
public class Annotations {
  @BeforeAll
  static void beforeAll(){
      System.out.println("Before All Executed");
  }

  @Test
  void sampleTest1() {
      System.out.println("Test 1");
  }

  @Test
  void sampleTest2() {
      System.out.println("Test 2");
   }

  @AfterAll
  static void afterAll(){
      System.out.println("After All Executed");
  }
}
```
**Output :**
```
Before All Executed
Test 1
Test 2
After All Executed
```
---
## Test Instance Lifecycle

By default, JUnit 5 creates a **new test class instance for every test method** (`PER_METHOD`).

- `@BeforeAll` and `@AfterAll` execute once per test class.
    
- By default, these methods must be `static` because they execute without a test class instance.
    

### Test Instance Lifecycle Options

- `PER_METHOD` **(Default):** A new test class instance is created for every test method.
    
- `PER_CLASS`**:** Only one test class instance is created and shared across all test methods. `@BeforeAll` and `@AfterAll` do not need to be static.
    

### Example

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
public class Annotations {

    @BeforeAll
    void beforeAll() {
        System.out.println("Before All Executed");
    }

    @Test
    void sampleTest1() {
        System.out.println("Test 1");
    }

    @Test
    void sampleTest2() {
        System.out.println("Test 2");
    }

    @AfterAll
    void afterAll() {
        System.out.println("After All Executed");
    }
}
```


---
#Testing
