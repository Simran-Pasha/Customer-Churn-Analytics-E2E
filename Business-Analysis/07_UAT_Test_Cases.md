# User Acceptance Testing (UAT) Test Cases

**Project:** Customer Churn Risk & Retention Analytics System  
**Prepared By:** Simran Pasha  
**Version:** 1.0  
**Status:** Portfolio Case Study — Proposed Solution

---

## 1. Introduction

This document defines proposed User Acceptance Testing (UAT) scenarios for the Customer Churn Risk & Retention Analytics System.

UAT is performed by business users to verify whether the solution meets agreed business requirements and acceptance criteria.

The test cases below are planned scenarios. They have not been executed against a production system.

## 2. UAT Objectives

- Validate business requirements against expected system behaviour.
- Verify dashboard metrics and reporting accuracy.
- Check customer segmentation and filtering functionality.
- Validate data quality checks.
- Verify proposed customer review and follow-up capabilities.
- Identify defects or gaps before business acceptance.

## 3. UAT Test Cases

### UAT-01: Validate Overall Customer Churn Metrics

**Related Requirement:** FR-01  
**User Story:** US-01

**Preconditions:**
- Churn reporting data is available.
- Dashboard is accessible to the authorised user.

**Test Steps:**
1. Open the customer churn dashboard.
2. Locate the overall churn KPI section.
3. Check total customer count.
4. Check churned customer count.
5. Verify the churn rate against the approved calculation.

**Expected Result:**

The dashboard should display accurate customer counts and churn rate based on validated reporting data.

**Test Status:** Not Run.

### UAT-02: Validate Customer Segmentation

**Related Requirement:** FR-02  
**User Story:** US-02

**Preconditions:**
- Customer segment data is available.

**Test Steps:**
1. Open the churn dashboard.
2. Select a contract type filter.
3. Review the displayed churn metrics.
4. Select a customer tenure segment.
5. Compare the updated results.

**Expected Result:**

The dashboard should display the correct churn metrics for the selected customer segments.

**Test Status:** Not Run.

### UAT-03: Validate Monthly Revenue Exposure

**Related Requirement:** FR-03  
**User Story:** US-03

**Preconditions:**
- Validated customer and billing data is available.
- Revenue calculation has been approved.

**Test Steps:**
1. Open the revenue exposure report.
2. Review the displayed monthly revenue exposure.
3. Compare the result against the approved calculation.
4. Apply a relevant customer segment filter.

**Expected Result:**

Revenue exposure should be calculated and displayed consistently with the approved business definition.

**Test Status:** Not Run.

### UAT-04: Validate High-Risk Customer Review

**Related Requirement:** FR-04  
**User Story:** US-04

**Preconditions:**
- Approved risk criteria are available.
- Eligible customer-level data is available.
- User has appropriate access permissions.

**Test Steps:**
1. Open the proposed customer risk-review section.
2. Review the displayed risk indicators.
3. Check whether eligible customer records match the approved business rules.
4. Verify that risk categories are displayed clearly.

**Expected Result:**

Eligible customer records should be displayed with the correct approved risk indicators.

**Test Status:** Not Run.

### UAT-05: Validate Data Quality Checks

**Related Requirement:** FR-05  
**User Story:** US-05

**Preconditions:**
- Test data containing valid and invalid records is available.

**Test Steps:**
1. Run the proposed data validation process.
2. Check for missing required values.
3. Check for duplicate customer records.
4. Check invalid data types.
5. Review the validation results.

**Expected Result:**

The validation process should identify and report the defined data quality issues.

**Test Status:** Not Run.

### UAT-06: Validate Retention Follow-Up Tracking

**Related Requirement:** FR-06  
**User Story:** US-06

**Preconditions:**
- Suitable CRM or retention activity data is available.
- User has authorised access.

**Test Steps:**
1. Open the retention follow-up report.
2. Review customer follow-up status.
3. Check available follow-up dates and outcomes.
4. Verify that pending activities are displayed correctly.

**Expected Result:**

Available retention activity information should be displayed accurately.

**Test Status:** Not Run.

### UAT-07: Validate Dashboard Filters

**Related Requirement:** FR-07  
**User Story:** US-07

**Preconditions:**
- Dashboard is available.

**Test Steps:**
1. Open the dashboard.
2. Apply a customer segment filter.
3. Observe the updated visuals.
4. Clear the filter.
5. Check the default dashboard view.

**Expected Result:**

Dashboard visuals should update correctly when filters are applied and return to the default view when filters are cleared.

**Test Status:** Not Run.

### UAT-08: Validate User Access Permissions

**Related Requirement:** FR-08  
**User Story:** US-08

**Preconditions:**
- Test user accounts with different access roles are available.

**Test Steps:**
1. Log in using an authorised test account.
2. Attempt to access permitted customer information.
3. Log in using a restricted test account.
4. Attempt to access restricted information.

**Expected Result:**

Access should be granted or restricted according to the approved user permissions.

**Test Status:** Not Run.

---

## 4. UAT Test Summary

| Test Case ID | Test Scenario | Status |
|---|---|---|
| UAT-01 | Overall churn metrics | Not Run |
| UAT-02 | Customer segmentation | Not Run |
| UAT-03 | Monthly revenue exposure | Not Run |
| UAT-04 | High-risk customer review | Not Run |
| UAT-05 | Data quality checks | Not Run |
| UAT-06 | Retention follow-up tracking | Not Run |
| UAT-07 | Dashboard filters | Not Run |
| UAT-08 | User access permissions | Not Run |

## 5. Defect Management

If a UAT test fails:

1. Record the defect with a unique reference ID.
2. Describe the expected and actual results.
3. Capture supporting evidence.
4. Assign the issue to the responsible team.
5. Retest after the correction.
6. Update the test status.

## 6. UAT Exit Criteria

The proposed solution would be considered ready for business acceptance when:

- All agreed critical test cases have been executed.
- Critical defects have been resolved.
- Failed test cases have been retested.
- Business users have reviewed the results.
- Appropriate business approval has been obtained.

## 7. Assumptions and Limitations

- These are planned UAT scenarios for a proposed solution.
- Test execution has not been performed.
- No test case is marked as Passed or Failed.
- Actual UAT requires a working solution, approved requirements and suitable test data.
- Final acceptance must be provided by authorised business stakeholders.

## 8. Document Status

**Status:** Draft — Portfolio Case Study.

**Prepared By:** Simran Pasha
