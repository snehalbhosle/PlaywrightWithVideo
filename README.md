# Playwright JUnit Test Automation with Video Recording

This project demonstrates how to use Playwright with JUnit 5 for browser automation, including video recording of test executions.

## Features

- Automated browser testing with Playwright
- JUnit 5 test framework integration
- Automatic video recording of test executions
- Screenshot and trace capture on test failure
- Example tests for login functionality

## Prerequisites

- Java 11 or higher
- Maven 3.6 or higher

## Setup

1. Clone the repository
2. Install dependencies and browsers:
   ```bash
   mvn compile
   ```

## Running Tests

To run all tests:
```bash
mvn test
```

To run a specific test class:
```bash
mvn test -Dtest=LoginTest
```

## Test Reports and Artifacts

- Test reports: `target/surefire-reports/`
- Video recordings: `target/videos/`
- Trace files: `target/traces/`

## Project Structure

```
src/test/java/
├── com/playwright/demo/
│   ├── base/BaseTest.java      # Base test class with setup/teardown
│   └── tests/LoginTest.java    # Test cases for login functionality
pom.xml                        # Maven configuration
```

## Viewing Test Execution

- The tests will run in headed mode by default
- Videos are automatically saved in the `target/videos` directory
- For CI/CD, you can set `headless: true` in `BaseTest.java`

## Dependencies

- Playwright Java
- JUnit 5
- Maven Surefire Plugin
- Playwright Maven Plugin
