A test result is the outcome of a test. It includes a pass/fail mark, and optionally a description and attachment.

In order to work with test results, make sure you have planned your test cases in a test run first.

## Create a test result

You can create a new test result by specifying its description, category, test run, and test case.
 
```java
TestResult testResult = new TestResult();
testResult
    .setDescription("This is what happend!")
    .setTestResultCategoryId(TestResultCategory.PASSED)
    .setTestRunId(testRun.getId())
    .setTestCaseId(testCase.getId())
    .setDraft(false);
client.testResults(project).create(testResult);
```

### Test result catogories

There are four test result categories, that correspondent with the categories in TestMonitor. 

```java
TestResultCategory.PASSED
TestResultCategory.CAUTION
TestResultCategory.FAILED
TestResultCategory.BLOCKING
```

### Draft state

Draft test results are considered as 'incomplete'. They don't have an affect on the outcome of a test case or test run. When you create a test result, the default draft state is 'true'. Make sure you set the draft state to 'false' in order to make your test results final.

### Attachments

If you want to add an attachment to a test result, you can use the `addAttachment` method:

```java
File file = new File(); // See the JAVA documentation on how to create or read a file object.
        
client.testResults(this.project).addAttachment(testResult, file);
```