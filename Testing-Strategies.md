## General Testing Plan

The general test plan for the project includes the following testing strategies:

1. **Unit Testing**: Individual components will be tested in isolation as they are being developed to ensure they function as expected. Mock data will be used to simulate external dependencies where necessary.

2. **Integration Testing**: The interaction between different modules and components will be tested to verify their proper integration and ensure data flows correctly across the system with mock data. This testing will be implemented as two features that interact with each other is developed.

3. **Mock Data**: Mock data will be used during testing to simulate real-world inputs and edge cases, ensuring the application performs as expected under various scenarios.

4. **Regression Testing**: After each change to the main branch, existing features will be re-tested to ensure new modifications don’t negatively affect the system.

5. **End-to-End Testing**: Complete workflows will be tested from start to finish in the last weekend of the last Customer Demo to ensure the product functions as a whole in real-life usage scenarios.

6. **Performance Testing**: The system's and external API's responsiveness and stability will be evaluated under load to ensure scalability and reliability.

This strategy aims to ensure comprehensive coverage and quality assurance at all levels of the development cycle.

### Backend

We will use Django's built-in testing framework, specifically **APITestCase** and **APIClient**, to ensure robust testing for the backend. These tools are well-suited for **unit**, **integration**, and **end-to-end testing** in the context of RESTful APIs and database interactions.

#### Unit Tests

###### Overview
Unit tests will focus on individual functions and methods in the backend logic, ensuring that they perform as expected in isolation. We will use Django's `TestCase` for unit testing backend functions and methods. This framework provides **database rollbacks after each test**, ensuring clean test execution.

###### Organization
- Unit tests will be organized under `./backend/core/tests/unit/`.
- Focus will be on individual components such as utility functions, serializers, and model methods.

###### Acceptance Criteria
- [ ] Unit tests are written for all new utility functions, serializers, and model methods.
- [ ] All unit tests are located in `./backend/core/tests/unit/`.

---

#### Integration Tests

###### Overview

Integration tests will validate interactions between different parts of the backend, such as models, serializers, and views. These tests will cover **edge cases, error handling, and data transformations**, ensuring the correctness of API endpoints and their responses.

###### Organization
- Integration tests will be organized under `./backend/core/tests/integration/`.

###### Acceptance Criteria
- [ ] Integration tests are written for each key API endpoint (e.g., User Management, Quizzes, Forum Questions).
- [ ] Integration tests validate serializer behavior and view logic comprehensively.
- [ ] All integration tests are located in `./backend/core/tests/integration/`.

---

#### End-to-End Tests

###### Overview

End-to-end tests will simulate real-world workflows, validating that APIs support complete user scenarios, such as registering a new user, taking a quiz, and posting to a forum.

###### Organization
- End-to-end tests will be located in `./backend/core/tests/e2e/`.
- These tests will cover workflows that span multiple API endpoints.

###### Acceptance Criteria
- [ ] At least one end-to-end test validates a complete user workflow for critical features (e.g., User Registration and Login, Quiz Submission, Forum Posting).
- [ ] All end-to-end tests are located in `./backend/core/tests/e2e/`.

---

##### Additional Notes

- Testing will include validation of edge cases, error handling, and performance for critical endpoints.
- **Code coverage** goal should be at least 80% coverage across all backend components.
- **CI/CD pipelines** should execute all tests automatically to ensure regressions are caught early.

Example Unit and Integration Tests Results :

![image](https://hackmd.io/_uploads/SJ3Fu_PmJl.png)

#### Frontend

Unit tests are only effective in areas without dependencies on external systems. Since most frontend functionality is tightly coupled with either the server or browser APIs, we focused on testing vanilla TypeScript utilities, such as relative date calculations, number differences, pluralization, and similar isolated functions.

We have chosen Vitest as our testing framework because it is versatile and built on top of our module bundler, Vite. Its clear and intuitive API, combined with its seamless integration with our existing tools, makes it a great choice.

The tests can be found under `./client/src/tests`

![CleanShot 2024-11-27 at 19.42.02@2x](https://hackmd.io/_uploads/rJ5y36Nmkx.png)

#### Mobile

As stated in the frontend section; the unit tests are only effective in areas without dependencies on external systems and since most mobile functionality is tightly coupled with either the server or browser APIs, we focused on testing vanilla TypeScript utilities, namely a function combining the different types of hints fetched from the backend. 

The tests can be found under [`./mobile/app/tests`](https://github.com/bounswe/bounswe2024group11/tree/main/mobile/app/tests)

Here is a sample test result from the CLI using Vitest:

![Screenshot 2024-11-27 at 21.25.31](https://hackmd.io/_uploads/r1TEEJHmJl.png)
