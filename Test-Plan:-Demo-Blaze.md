
# 1 Introduction
* **Purpose**: This document describes the test plan for the DemoBlaze website (https://www.demoblaze.com/), an e-commerce platform focused on electronic devices.
* **Scope**: This plan covers functional testing, usability testing, performance testing and security testing.

# 2 Test Goals
* Verify the functionality of sign up and log in.
* Validate contact form proper operation.
* Check the navigation and display of products categories (Cellphones, Laptops, Monitors).
* Verify the display of products details (specs and prices).
* Validate the functionality of the "About Us" and "Contact" sections. 
* Evaluate the performance of the website under simulated loads of attendees users.
* Identify possible security vulnerabilities (e.g. SQL injection, XSS).
* Evaluate the general usability of the website.

# 3. Test Scope
`In Scope:`
* Registration and login functionality.
* Contact form.
* Navigation and product category display.
* Product detail view.
* "About Us" and "Contact" sections.
* Performance under load.
* Basic security testing.
* General usability.

`Out of Scope:`
* Payment system integration (functionality not observed on the site).
* Exhaustive security testing.
* Compatibility testing with legacy browsers.

# 4. Test Strategy
`Test Types:`
* **Functional:** Black-box testing to verify that functionalities operate as expected.
* **Usability:** Evaluation of ease of use and user experience (UX).
* **Performance:** Load and stress testing to evaluate page response under different conditions.
* **Security:** Testing to identify common vulnerabilities.
* **Test Design Techniques:**
Equivalence Partitioning.
Boundary Value Analysis (BVA).
Use Case-based testing.

`Success Criteria:`
1. All functionalities must operate without critical errors.
2. The page must load within a reasonable timeframe.
3. The page must be user-friendly and intuitive.
4. No critical security vulnerabilities should be found.

# 5. Entry and Exit Criteria
`Entry Criteria:`
* Availability of a stable version of the website.
* Documentation of functional and non-functional requirements.

`Exit Criteria:`
* Comprehensive test report with all test results.
* Resolution of all critical defects.
* Approval of the defined success criteria.

# 6. Resources
* **Testing Team:** 1 Functional Tester, 1 Performance Tester, 1 Security Tester.
* **Software Tools:** JMeter for load testing, TestLink for test cases, Postman for API testing, Cypress for automated testing.
* **Test Data:** Test data for various scenarios (e.g., valid and invalid users, different product quantities, etc.).
* **Test Environment:** Environment similar to production for performance testing.

# 7. Schedule and Planning
**Phase 1:** Functional Testing (2 weeks). **Phase 2:** Usability Testing (1 week). **Phase 3:** Performance Testing (1 week). **Phase 4:** Security Testing (1 week).

# 8. Roles and Responsibilities
`Tester:` Victoria Rosas. (Planning, test case design, test execution, and results reporting).

# 9. Test Metrics
* Number of test cases executed.
* Number of test cases passed.
* Number of defects found.
* Page load time.
* Error rate under load.
