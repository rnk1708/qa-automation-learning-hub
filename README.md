# QA Automation Learning Hub

A structured, public learning and revision hub covering programming fundamentals, UI automation, test frameworks, BDD, and API testing. The repository includes interactive HTML guides, practical code examples, interview preparation, and a featured Playwright automation project.

## Live Website

**[Open the QA Automation Learning Hub](https://rnk1708.github.io/qa-automation-learning-hub/)**

## Learning and Revision Guides

| Guide | Topics | Open Guide |
|---|---|---|
| Java Programming | Core Java, variables, data types, control flow, methods, arrays, OOP, strings, exceptions and collections | [Java guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/java/) |
| JavaScript + TypeScript | JavaScript fundamentals, ES6+, functions, scope, arrays, objects, promises, async/await, TypeScript types, interfaces and generics | [JavaScript + TypeScript guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/javascript-typescript/) |
| Selenium WebDriver | Browser automation, locators, XPath, waits, WebElements, alerts, windows, frames, Actions and debugging | [Selenium guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/selenium/) |
| TestNG + Cucumber | TestNG annotations, XML suites, assertions, DataProvider, Gherkin, feature files, step definitions, hooks and runners | [TestNG + Cucumber guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/testng-cucumber/) |
| API Testing – Postman + Rest Assured | HTTP and REST fundamentals, JSON, Postman collections and scripts, Rest Assured requests, JSONPath and validation | [API Testing guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/api-testing/) |
| Playwright UI Automation | Playwright Test, locators, assertions, UI controls, fixtures, hooks, browser contexts, reporting and debugging | [Playwright guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/playwright/) |
| Playwright API Testing | APIRequestContext, request fixtures, HTTP methods, headers, authentication, JSON response assertions, API chaining and UI/API workflows | [Playwright API guide](https://rnk1708.github.io/qa-automation-learning-hub/guides/playwright-api/) |

The guides are intended for both first-time learners and revision. They include explanations, code examples, interview questions, edge cases, quizzes and revision checklists. Topics marked as additional coverage extend beyond the concepts explicitly shown in the course notes.

## Featured Practical Project

### OrangeHRM – Playwright Automation Framework

**[Open the project case study](https://rnk1708.github.io/qa-automation-learning-hub/projects/playwright-projects/orangehrm/)** · **[View the source repository](https://github.com/rnk1708/OrangeHRM-Playwright-Automation)**

A JavaScript-based UI automation project using Playwright Test and the Page Object Model.

The source repository documents **33 test cases across four application modules**:

| Module | Documented test cases |
|---|---:|
| Login | 10 |
| Admin | 7 |
| Recruitment | 6 |
| My Info | 10 |
| **Total** | **33** |

The framework repository includes page objects, custom fixtures, hooks, reusable utilities, JSON and Excel test data, Playwright HTML and Allure reporting configuration, browser project configuration, and a Jenkinsfile.

**Latest recorded full-suite result (19 December 2026):** Chromium — **28 passed, 1 failed, 4 skipped** (33 total), in 11.2 minutes. The one reported failure was **L01 – Verify Login Page Availability**. Four Admin cases are marked with Playwright's `test.fixme` and were intentionally skipped. This is the final recorded result for the current framework baseline; it is not a 100% pass. The project uses a public demo application whose availability and data can change. See the [source repository README](https://github.com/rnk1708/OrangeHRM-Playwright-Automation#latest-recorded-full-suite-result) for the complete execution record.

## Repository Structure

```text
qa-automation-learning-hub/
├── index.html
├── README.md
├── guides/
│   ├── java/
│   ├── javascript-typescript/
│   ├── selenium/
│   ├── testng-cucumber/
│   ├── api-testing/
│   ├── playwright/
│   └── playwright-api/
├── projects/
│   ├── selenium-projects/
│   ├── cucumber-projects/
│   ├── api-automation-projects/
│   └── playwright-projects/
│       └── orangehrm/
├── resources/
│   ├── interview-questions/
│   ├── cheat-sheets/
│   └── test-design-documents/
└── assets/
    ├── css/
    ├── js/
    └── images/
```

## What You'll Find Here

- Beginner-to-interview-focused explanations.
- Practical examples in Java, JavaScript, TypeScript and API testing.
- Selenium, TestNG, Cucumber, Postman, Rest Assured and Playwright references.
- Common errors, debugging approaches and edge-case discussions.
- Interview questions, quizzes and revision checklists.
- A practical Playwright project with source-code and design-document links.

## How to Use This Hub

1. Start with the relevant language or tool fundamentals.
2. Follow the examples in your IDE, browser or API client.
3. Reproduce the examples rather than only reading them.
4. Use the interview questions and quizzes to check understanding.
5. Explore the OrangeHRM case study to see how the concepts are applied in a project.

## Purpose

This repository is a personal QA Automation knowledge base and learning portfolio, documenting practical work and structured learning towards software quality engineering and automation testing.

## Author

**Ronak Maheria**

GitHub: [@rnk1708](https://github.com/rnk1708)

## Disclaimer

The learning guides are provided for educational and revision purposes. Examples may need adjustments for current browser, library, application or environment versions. Do not publish passwords, access tokens, private test data or other credentials in this public repository.
