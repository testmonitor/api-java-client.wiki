A test case describes an executable action to verify if the expected result is met.

In order to work with test cases, make sure you have created a project with a test suite first.

## Get a list of test cases

To get a list of test cases, use the list method:

```java
Project project = client.projects().get(1);
ArrayList<TestCase> testCase = client.testCases(project).list();
```

This will get a paginated list of test cases for project ID 1.

### Pagination

You can request a different page and change the record limit simply by passing them as arguments:

```java
Project project = client.projects().get(1);
ArrayList<TestCase> testCase = client.testCases(project).list(4, 10);
```

This will retrieve the fourth page using a list of 10 records, i.e., records 31 through 40.

## Get a single test case

To get a single test case, use the get method, which takes a test suite ID as parameter:

```java
Project project = client.projects().get(1);
TestCase testCase = client.testCases(project).get(1);
```

You can access its properties by using its getters:

```java
Project project = client.projects().get(1);
TestCase testCase = client.testCases(project).get(1);

System.out.println(testCase.getId());
System.out.println(testCase.getName());
```

This will output the test case ID and name.

## Create a test case

You can create a new test case by using the create method and specifying its name as a parameter.
 
```java
TestCase testCase = client.testCases(project).create("A Test Case", testSuite));
```

The client provides a convenient `findOrCreate` method. This will try to find a test suite matching the given name first - otherwise, it will be created.

```java
Project project = client.projects().get(1);
TestCase testCase = client.testCases(project).findOrCreate("A Test Case", testSuite));
```

This will look for a test case named "A Test Case"; when it's present, it will return this test case as an object. Otherwise, it will create a new test case using that name and return it as an object.

## Updating a test case

Updating a test case is just a matter of using the setters and the update method:

```java
Project project = client.projects().get(1);
TestCase testCase = client.testCases(project).get(1);

testCase.setName("A New Name");

client.testCases(project).update(testCase);
```