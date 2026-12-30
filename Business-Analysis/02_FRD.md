# Functional Requirements Document (FRD)

## Project Title: Customer Churn Risk & Retention Analytics System

**Prepared By:** Simran Pasha  
**Version:** 1.0  
**Document Status:** Portfolio Case Study — Proposed Solution

---

## 1. Introduction

This document defines the functional requirements for a proposed Customer Churn Risk & Retention Analytics System.

The proposed solution builds on the existing Customer Churn Analytics project, which analysed 7,043 customer records using Excel, MySQL/SQL and Power BI.

The purpose is to translate the identified business needs into specific system functions that could support churn monitoring and retention decision-making.

## 2. System Overview

The proposed solution will use customer and billing data to support:

- Customer churn reporting.
- Churn segmentation by contract type and tenure.
- Monthly revenue exposure analysis.
- Identification of customer segments requiring retention review.
- Data validation before reporting refresh.
- Monitoring of retention follow-up activities, where suitable CRM data is available.

These are proposed future-state capabilities and are not claimed as implemented features.

## 3. Functional Requirements

### FR-01: Customer Churn Overview

**Description:** The system shall display an overview of customer churn.

**Expected Behaviour:**
- Display total customer records included in the reporting dataset.
- Display churned customer count.
- Display overall churn rate.
- Display relevant reporting period.

**Priority:** Must Have.

### FR-02: Churn Segmentation

**Description:** The system shall allow authorised users to analyse churn across customer segments.

**Expected Behaviour:**
- Filter and compare churn by contract type.
- Analyse churn patterns by customer tenure.
- Allow users to explore available service and payment categories.
- Display relevant churn metrics for selected segments.

**Priority:** Must Have.

### FR-03: Monthly Revenue Exposure

**Description:** The system shall provide visibility into monthly revenue associated with churned customers.

**Expected Behaviour:**
- Display monthly revenue exposure using an agreed business definition.
- Allow analysis across relevant customer segments.
- Support comparison of revenue exposure between segments.

**Priority:** Must Have.

### FR-04: High-Risk Customer Review

**Description:** The proposed solution shall support the identification and review of customer segments that may require retention attention.

**Expected Behaviour:**
- Display selected risk indicators based on approved business rules.
- Allow authorised users to review potentially high-risk customer records, where customer-level data is available.
- Support prioritisation for retention review.

**Priority:** Must Have.

**Note:** Risk criteria and thresholds must be agreed with business stakeholders. Existing historical churn analysis does not by itself prove that an individual customer will churn.

### FR-05: Data Validation

**Description:** The proposed reporting process shall include data validation before dashboard refresh.

**Expected Behaviour:**
- Check required fields for missing values.
- Check for duplicate customer records using an agreed unique identifier.
- Validate key reporting fields and data types.
- Identify discrepancies for analyst review.
- Prevent or flag reporting refresh when critical validation checks fail, according to approved rules.

**Priority:** Must Have.

### FR-06: Retention Follow-Up Tracking

**Description:** The proposed solution shall support monitoring of retention follow-up activities when CRM information is available.

**Expected Behaviour:**
- Record or display customer follow-up status.
- Display follow-up date and outcome where available.
- Allow authorised users to review pending follow-ups.
- Support reporting on retention activity.

**Priority:** Should Have.

**Dependency:** Availability of suitable CRM data or an approved integration.

### FR-07: Reporting and Dashboard Filters

**Description:** The system shall provide interactive reporting capabilities.

**Expected Behaviour:**
- Allow users to filter reporting by available business dimensions.
- Update relevant dashboard visuals when filters change.
- Display clear KPI definitions and reporting context.
- Allow users to compare churn patterns across selected segments.

**Priority:** Must Have.

### FR-08: Data Access and Security

**Description:** The proposed solution shall restrict access to customer information based on authorised user roles.

**Expected Behaviour:**
- Provide access according to approved user permissions.
- Restrict sensitive customer-level information to authorised users.
- Follow applicable organisational data privacy policies.

**Priority:** Must Have.

---

## 4. Non-Functional Requirements (NFR)

Non-functional requirements describe the quality and operating expectations of the proposed solution.

| ID | Requirement | Proposed Expectation |
|---|---|---|
| NFR-01 | Performance | Dashboard visuals should load within 5 seconds under agreed test conditions. |
| NFR-02 | Data Accuracy | Reported metrics should reconcile with validated source data. |
| NFR-03 | Security | Customer information should be accessible only to authorised users. |
| NFR-04 | Availability | Reporting should be available during agreed business hours. |
| NFR-05 | Usability | Dashboard navigation and KPI definitions should be clear to business users. |
| NFR-06 | Refresh | Daily reporting refresh by 8:00 AM, subject to source-data availability and business approval. |

**Note:** These are proposed quality expectations, not measured or verified system performance results.

## 5. Business Rules

1. Churn rate must use an agreed definition and reporting denominator.
2. Monthly revenue exposure must use an agreed revenue calculation.
3. Risk indicators and thresholds must be approved by business stakeholders.
4. Only authorised users may access customer-level information.
5. Reporting should use validated data.
6. Retention follow-up reporting depends on the availability of reliable activity data.

## 6. Assumptions and Dependencies

- Required customer and billing data will be available.
- Business stakeholders will approve KPI definitions.
- Data quality rules will be agreed before implementation.
- CRM data or integration will be available if follow-up tracking is required.
- Access permissions will be defined by the organisation.

## 7. Out of Scope

- Real-time machine learning prediction API.
- Automated customer offers without business approval.
- Production CRM integration as part of this portfolio project.
- Actual implementation of automated retention campaigns.

## 8. Acceptance Considerations

The proposed requirements would need to be reviewed with business stakeholders and validated through appropriate testing before any real-world implementation.

No production implementation, UAT approval or business sign-off is claimed in this portfolio case study.

## 9. Document Status

**Status:** Draft — Portfolio Case Study.

**Prepared By:** Simran Pasha
