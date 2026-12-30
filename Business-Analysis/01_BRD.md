# Business Requirements Document (BRD)

**Project Title:** Customer Churn Risk & Retention Analytics System  
**Prepared By:** Simran Pasha  
**Version:** 1.0  
**Document Status:** Portfolio Case Study — Proposed Solution

## 1. Executive Summary

The Customer Churn Analytics project analysed 7,043 customer records to identify churn patterns and monthly revenue exposure across contract types, tenure, payment methods and service segments.

The analysis identified higher churn patterns among month-to-month and shorter-tenure customers.

The proposed solution is to develop an early-warning reporting process that helps retention teams identify potentially at-risk customers, prioritise follow-ups and monitor retention activities.

## 2. Business Problem

The business relies on retrospective churn analysis to understand customer losses. Without a structured process to identify and prioritise potentially at-risk customers, retention teams may miss opportunities for timely customer engagement.

## 3. Business Objectives

- Identify customer segments with higher churn patterns.
- Provide visibility into churn rate and monthly revenue exposure.
- Help retention teams prioritise potentially at-risk customers.
- Improve reporting reliability through data validation.
- Support monitoring of customer follow-up and retention outcomes.

## 4. Proposed Success KPIs

- Target a 15% relative reduction in monthly churn within two quarters after implementation.
- Target daily data refresh completion by 8:00 AM.
- Target at least 85% of eligible high-risk customers being contacted within 48 hours.

*These are proposed business targets, not achieved results.*

## 5. Project Scope

**In Scope:**
- SQL-based churn analysis and reporting.
- Power BI churn and retention dashboards.
- Customer segmentation by contract type and tenure.
- Data validation and reconciliation checks.
- Prioritised customer review lists.

**Out of Scope — Phase 1:**
- Real-time machine-learning prediction API.
- External call-centre dialler integration.
- Automated customer offers without business approval.

## 6. Key Stakeholders

- Business Sponsor / Management
- Retention Manager
- Retention Agents
- Finance Team
- Data Analyst
- Data Engineer
- Development / BI Team
- QA and Business UAT Users

## 7. High-Level Business Requirements

- **BR-01:** Provide churn metrics across customer segments.
- **BR-02:** Show monthly revenue exposure associated with customer churn.
- **BR-03:** Help authorised users identify potentially high-risk customer cohorts.
- **BR-04:** Validate reporting data before dashboard refresh.
- **BR-05:** Support retention follow-up and outcome tracking where CRM data is available.
- **BR-06:** Protect customer information through appropriate access controls.

## 8. Assumptions and Dependencies

- Required customer and billing data is available.
- Business stakeholders approve KPI definitions and risk criteria.
- CRM integration is subject to system availability and approval.
- Customer information must follow approved privacy and access policies.

## 9. Risks

- Incomplete or delayed source data.
- Incorrect churn or revenue definitions.
- Inappropriate customer risk thresholds.
- Unauthorised access to customer information.

## 10. Approval

This document is a proposed portfolio case study and has not received actual business sponsor approval or production sign-off.
