# unit test — Unit testing framework

[JUnit4](https://www.journaldev.com/22674/android-unit-testing-junit4)

[JUnit4_](https://www.vogella.com/tutorials/JUnit4/article.html)


### Overview:
JUnit is a popular unit-testing framework in the Java ecosystem. Unit testing is testing every unit of your code. JUnit is a test framework which uses annotations to identify methods that specify a test. 

### JUnit naming conventions:
There are several potential naming conventions for JUnit tests. A widely-used solution for classes is to use the "Test" suffix at the end of test classes names.

As a general rule, a test name should explain what the test does. If that is done correctly, reading the actual implementation can be avoided.
One possible convention is to use the "should" in the test method name. For example, "ordersShouldBeCreated" or "menuShouldGetActive". This gives a hint what should happen if the test method is executed.

Another approach is to use "Given[ExplainYourInput]When[WhatIsDone]Then[ExpectedResult]" for the display name of the test method

## Using JUnit 4
* ### Defining test methods:
JUnit uses annotations to mark methods as test methods and to configure them. A JUnit test is a method contained in a class which is only used for testing. This is called a Test class. To define that a certain method is a test method, annotate it with the @Test annotation. The following table gives an overview of the most important annotations in JUnit for the 4.x and 5.x versions. All these annotations can be used on methods. 

![Screenshot 2021-09-05 at 22-32-48 Unit Testing with JUnit 4 - Tutorial](https://user-images.githubusercontent.com/80418742/132134460-a28c27e8-1bce-4ae0-a436-b0f1d571bed1.png)

### * Assert statements
JUnit provides static methods to test for certain conditions via the Assert class. These assert statements typically start with assert. They allow you to specify the error message, the expected and the actual result. An assertion method compares the actual value returned by a test to the expected value. It throws an AssertionException if the comparison fails.

* ### JUnit test suites
Running a test suite executes all test classes in that suite in the specified order. A test suite can also contain other test suites.

* ### Disabling tests
The @Ignore annotation allow to statically ignore a test. Alternatively you can use Assume.assumeFalse or Assume.assumeTrue to define a condition for the test. Assume.assumeFalse marks the test as invalid, if its condition evaluates to true. Assume.assumeTrue evaluates the test as invalid if its condition evaluates to false.

* ### Parameterized test
JUnit allows you to use parameters in a tests class. This class can contain one test method and this method is executed with the different parameters provided. You mark a test class as a parameterized test with the @RunWith(Parameterized.class) annotation.

### Dependencies:
Whenever to start a new Android Studio Project, JUnit dependency is already present in the build.gradle(also Expresso Dependency). 

<img width="417" alt="pic" src="https://user-images.githubusercontent.com/80418742/132134415-7a840623-a7ef-446a-bce8-1216f739b8bc.PNG">

### Project Structure:

![Screenshot 2021-09-05 at 22-40-56 Android Unit Testing - JUnit4 - JournalDev](https://user-images.githubusercontent.com/80418742/132134594-8a96a1b3-9122-4ab4-a444-d24c1a0b6eff.png)


