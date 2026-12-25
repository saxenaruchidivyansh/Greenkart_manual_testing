GreenKart Manual Testing Project

Project Overview

GreenKart is a sample grocery-shopping website used for hands-on manual
testing practice. This project documents functional and negative testing
activities performed from a QA tester's perspective.


Project Objectives


Understand the manual testing process.

Identify test scenarios and write test cases.

Execute test cases and record actual results.

Report observed issues with clear reproduction steps.

Maintain organized QA documentation for a portfolio.


Scope of Testing

The current practice covers: - Homepage: page loading, logo, search box,
product display, and Add to Cart button visibility. - Shopping Cart:
cart behavior, product quantity controls, and checkout behavior. -
Negative Testing: boundary and unexpected-input/interaction scenarios
where applicable.


Testing Approach

Testing is performed manually using a web browser. Test scenarios, test
cases, execution results, and bug reports are maintained in Excel.


Tools Used


Microsoft Excel --- test scenarios, test cases, test execution records, and bug reports.

Web browser --- manual execution and observation.

GitHub --- version control and portfolio documentation.



Jira has not yet been used for this project. Jira bug reporting is
planned as a future learning activity.



Project Documents

The repository is intended to contain these documents:



  File                                Purpose



  Test_Scenarios.xlsx               High-level conditions and features
                                      to test


  Homepage_Test_Execution.xlsx      Homepage test execution results


  Cart_Test_Execution.xlsx          Shopping cart test execution
                                      results


  Negative_Test_Cases.xlsx          Negative test cases and edge-case
                                      checks


  Bug_Report.xlsx                   Defects observed during testing

File names in the repository may differ slightly from this list; use the
actual uploaded file names.


Execution Summary

Homepage

The following homepage checks were recorded as Pass: - Homepage
opens successfully. - GreenKart logo is visible. - Search box is
visible. - Vegetable products are displayed. - Add to Cart buttons are
visible.


Shopping Cart

Cart testing included product quantity and checkout behavior. Refer to
Cart_Test_Execution.xlsx for the recorded execution results.


Bugs Observed

The following observations were documented for review:



  Bug ID                  Summary                 Module



  GKT-BUG-001             Checkout button does    Shopping Cart
                          not respond when the
                          cart is empty           


  GKT-BUG-002             Product is removed      Shopping Cart
                          immediately when the
                          minus button is clicked 
                      at quantity 1           



Note: These are observed behaviors. Confirm the expected application
behavior or requirements before treating each observation as a verified
defect.


Bug Reporting Details

Each bug report should include: - Bug ID and concise title - Module and
test environment - Preconditions and test data - Steps to reproduce -
Expected result and actual result - Severity, priority, and status


Learning Outcomes

Through this project, I am practicing: - Test scenario and test case
design - Positive and negative testing - Test execution and result
documentation - Defect identification and reporting - QA documentation
and GitHub portfolio management


Disclaimer

This is a learning and portfolio project. Testing observations are based
on the behavior encountered during practice and are not claims about a
production system.

