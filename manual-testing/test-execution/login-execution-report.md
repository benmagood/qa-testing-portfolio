# SauceDemo – Login Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Application | SauceDemo |
| Module | Login / Authentication |
| Testing Type | Manual Functional Testing |
| Tester | Ben Magudu |
| Execution Date | 21 December 2026 |
| Test Environment | Web Browser |

## 2. Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases Executed | 7 |
| Passed | 7 |
| Failed | 0 |
| Blocked | 0 |
| Pass Rate | 100% |

## 3. Test Execution Results

| Test Case ID | Scenario | Actual Result | Status |
|---|---|---|---|
| TC02 | Both credentials empty | Username is required | PASS |
| TC03 | Valid username, incorrect password | Username and password do not match | PASS |
| TC04 | Both credentials incorrect | Username and password do not match | PASS |
| TC05 | Incorrect username, valid password | Username and password do not match | PASS |
| TC06 | Valid username, empty password | Password is required | PASS |
| TC07 | Empty username, valid password | Username is required | PASS |
| TC08 | Valid username, valid password | Successful login, redirected to Products view | PASS |

## 4. Overall Conclusion

All six executed login test cases passed.

The application correctly rejected invalid or incomplete credentials, displayed appropriate validation messages and prevented unauthorised access to the inventory page.

No defects were identified during these six test executions.

## 5. Limitations

Testing was limited to the six documented login scenarios.

Additional testing is required to evaluate other login conditions, account behaviours and application functionality.