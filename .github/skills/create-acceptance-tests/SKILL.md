---
name: create-acceptance-tests
description: >
  Implements Robot Framework acceptance tests for the CSV upload application using
  the Browser library and best practices. Use this when asked to create acceptance tests or
  when asked to implement Robot Framework tests for the application.
---

To create a Robot Framework test for the application, follow these steps:

1. Ensure that the test hierarchy is well-structured. Create a directory named `atest`
in the root of the project if it doesn't already exist. Inside the `atest` directory,
create a subdirectory named `tests` to store the acceptance tests. Create a `resources`
directory inside `atest` to store any resource files needed for the tests.

2. Ensure the test environment is set up correctly. Unless already in a virtual environment,
check if an existing virtual environment is available and activate it. If not, create a new
virtual environment and activate it. Then, install the required dependencies by running:
```bash
pip install -r requirements.txt
rfbrowser init
```

3. Analyze the user prompt and identify where the prompted test should be implemented. For
example, if the prompt is to create a test for the CSV upload functionality, the test should be
placed in a file named `test_csv_upload.robot` inside the `atest/tests` directory. Create new
test files as needed based on the functionality being tested.

4. Ensure the prompted test case is clear and ask for confirmation if the requirements are
ambiguous. For example, if the prompt is to create a test for "data visualization," ask for
clarification on what specific aspects of data visualization should be tested (e.g., table
rendering, chart generation).

5. Implement the test case using the Robot Framework syntax and the Browser library keywords,
which can be found from https://marketsquare.github.io/robotframework-browser/Browser.html.
Make sure to include setup and teardown steps as needed, and use resource files for any common
keywords or variables to maintain code reusability and readability. Don't use Browser library
keywords directly in the test cases; instead, create custom keywords in the resource files that
utilize the Browser library keywords to interact with the application. The test cases are written
using Gherkin syntax. For example:
```text
Given I am on the CSV upload page
When I upload a valid CSV file
Then I should see the data visualized correctly
```

6. After implementation, run robocop to check for any code quality issues or deviations from best
practices. Address any issues identified by robocop to ensure that the tests are maintainable and
adhere to the established coding standards.
```bash
robocop check atest/tests/test_csv_upload.robot
```

7. Finally, execute the tests to verify that they are functioning correctly and that the
application behaves as expected under the tested scenarios. Use the command:
```bash
robot atest/tests/test_csv_upload.robot
```
Make sure to replace `test_csv_upload.robot` with the actual test file you created.
