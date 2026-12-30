# Acceptance Criteria — Customer Churn Risk & Retention Analytics

**Project:** Customer Churn Risk & Retention Analytics System  
**Prepared By:** Simran Pasha  
**Version:** 1.0  
**Status:** Portfolio Case Study — Proposed Solution

---

## 1. Introduction

This document defines the acceptance criteria for the user stories created for the proposed Customer Churn Risk & Retention Analytics System.

Acceptance criteria describe the conditions that must be satisfied for a requirement to be considered complete.

The scenarios below use the Given / When / Then format.

## 2. Acceptance Criteria

### AC-01/US-01: View Overall Customer Churn

**Related Requirement:** FR-01

**Acceptance Criteria:**

- The dashboard must display the total customer record count.
- The dashboard must display the churned customer count.
- The dashboard must display the overall churn rate.
- The displayed metrics must match the validated reporting data.

**Gherkin Scenario:**

```gherkin
Given the churn reporting dashboard is available
When the Retention Manager opens the dashboard
Then the total customer count, churned customer count and churn rate should be displayed
```

### AC-02/US-02: Analyse Churn by Customer Segments

**Related Requirement:** FR-02

**Acceptance Criteria:**

- Users must be able to filter churn by contract type.
- Users must be able to analyse churn by customer tenure.
- Available service and payment categories must be accessible for analysis.
- Segment-level metrics must update according to the selected filters.

**Gherkin Scenario:**

```gherkin
Given the churn dashboard contains customer segment data
When the Business Analyst selects a contract type
Then the dashboard should display the relevant churn metrics for that contract type
```

### AC-03/US-03: Monitor Monthly Revenue Exposure

**Related Requirement:** FR-03

**Acceptance Criteria:**

- The dashboard must display monthly revenue exposure using an approved calculation.
- Users must be able to analyse revenue exposure across relevant customer segments.
- Revenue figures must be consistent with validated reporting data.

**Gherkin Scenario:**

```gherkin
Given validated customer and billing data is available
When the Finance Manager opens the revenue exposure report
Then the report should display monthly revenue exposure based on the approved business definition
```

### AC-04/US-04: Review Potentially High-Risk Customers

**Related Requirement:** FR-04

**Acceptance Criteria:**

- The proposed solution must display risk indicators based on approved business rules.
- Authorised users must be able to review eligible customer records where customer-level data is available.
- Risk categories must be clearly displayed.
- The system must not present historical churn patterns as confirmed predictions of individual customer churn.

**Gherkin Scenario:**

```gherkin
Given approved risk criteria and eligible customer-level data are available
When the Retention Agent opens the high-risk customer review
Then the system should display eligible customer records with their corresponding risk indicators
```

### AC-05/US-05: Validate Reporting Data

**Related Requirement:** FR-05

**Acceptance Criteria:**

- Required fields must be checked for missing values.
- Duplicate records must be identified using an agreed unique identifier.
- Invalid data types and reporting discrepancies must be flagged.
- Critical validation failures must be reported before dashboard refresh.

**Gherkin Scenario:**

```gherkin
Given customer data is submitted for reporting validation
When the Data Analyst runs the validation process
Then missing values, duplicate records and invalid data should be identified and reported
```

### AC-06/US-06: Track Retention Follow-Up Activities

**Related Requirement:** FR-06

**Acceptance Criteria:**

- Follow-up status must be available where CRM or retention activity data exists.
- Follow-up dates and outcomes should be displayed where recorded.
- Authorised users must be able to review pending follow-ups.
- Missing CRM information must not be presented as completed follow-up activity.

**Gherkin Scenario:**

```gherkin
Given retention activity data is available
When the Retention Manager opens the follow-up report
Then the report should display available customer follow-up statuses and outcomes
```

### AC-07/US-07: Filter and Explore Dashboard Reports

**Related Requirement:** FR-07

**Acceptance Criteria:**

- Users must be able to apply available dashboard filters.
- Relevant visuals must update according to the selected filters.
- KPI definitions and reporting context must be accessible.
- Clearing filters must restore the default report view.

**Gherkin Scenario:**

```gherkin
Given the dashboard is displaying the default report
When the Management User selects a customer segment filter
Then the relevant dashboard visuals should update to reflect the selected segment
```

### AC-08/US-08: Access Customer Information Securely

**Related Requirement:** FR-08

**Acceptance Criteria:**

- Users must only access information permitted by their assigned roles.
- Restricted customer information must not be visible to unauthorised users.
- Access permissions must follow approved organisational security policies.

**Gherkin Scenario:**

```gherkin
Given a user has been assigned a specific access role
When the user attempts to access customer information
Then the system should allow or restrict access according to the assigned permissions
```

---

## 3. Acceptance Criteria Summary

| User Story | Requirement | Main Validation |
|---|---|---|
| US-01 | FR-01 | Churn KPIs displayed correctly |
| US-02 | FR-02 | Segment filters work correctly |
| US-03 | FR-03 | Revenue exposure is calculated correctly |
| US-04 | FR-04 | Approved risk indicators are displayed |
| US-05 | FR-05 | Data validation identifies discrepancies |
| US-06 | FR-06 | Follow-up information is displayed where available |
| US-07 | FR-07 | Dashboard filters update visuals |
| US-08 | FR-08 | Role-based access is enforced |

## 4. Notes and Assumptions

- These acceptance criteria describe proposed system behaviour.
- Risk criteria, KPI definitions and access permissions require business approval.
- CRM-dependent scenarios require suitable source data or integration.
- The scenarios have not been executed against a production system.
- No UAT pass status or business sign-off is claimed.

## 5. Document Status

**Status:** Draft — Portfolio Case Study.

**Prepared By:** Simran Pasha
