# KPI Experiment Analysis – Onboarding Campaign Evaluation

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign to improve user conversion and early engagement.

Users were divided into two groups:

* Control Group – Existing onboarding experience
* Treatment Group – New onboarding campaign experience

The objective of this experiment was to determine whether the new onboarding experience should be rolled out to all users.

---

## Business Problem Statement

The business needs to decide whether the new onboarding and activation campaign should be launched to all users.

This decision impacts product, marketing, customer success, and business leadership teams.

The primary objective is to improve Paid Conversion Rate while maintaining a positive user experience.

Potential risks include increased refund requests, higher support ticket volume, lower engagement, and reduced revenue quality.

A recommendation should only be made after evaluating experiment results, statistical significance, and guardrail metrics.

---

## Dataset Description

The dataset contains user-level experiment data including:

* User ID
* Experiment Group
* Region
* Device Type
* Traffic Source
* Plan Type
* Landing Page Visit
* Trial Start
* Onboarding Completion
* Paid Conversion
* Revenue
* Refund Requests
* Support Tickets
* Engagement Score
* Days to Convert

Total Users: 1,400
The dataset was provided as part of the KPI experiment assessment and contains user-level onboarding and conversion activity.

* Control Group: 690 Users
* Treatment Group: 710 Users

---

## North Star Metric

### Paid Conversion Rate

Formula:

Paid Conversion Rate = Converted Users / Total Users

### Why This Metric?

Paid Conversion Rate directly measures the percentage of users who become paying customers.

It is closely aligned with business growth and revenue objectives.

Supporting metrics such as landing page visits, trial starts, and onboarding completion contribute to conversion but do not directly represent business value.

### Risk of Optimizing Blindly

Focusing only on conversion rate could increase refunds, support requests, or attract lower-quality customers.

Therefore, guardrail metrics were also evaluated.

---

## KPI Tree Summary

### North Star Metric

* Paid Conversion Rate

### Primary Drivers

1. Landing Page Visit Rate
2. Onboarding Completion Rate
3. Trial Start Rate

### Sub Drivers

Landing Page Visits:

* Traffic Quality
* CTA Effectiveness

Onboarding Completion:

* UX Simplicity
* Activation Messaging

Trial Start Rate:

* Offer Relevance
* Pricing Fit

### Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Engagement Score
* Days To Convert

---

## Data Quality Checks

20 duplicate user IDs were found.

Binary columns were validated and contained only valid values (0 and 1).

A small number of missing values were observed in some segmentation fields and were retained for analysis.
The following validation checks were performed:

### Missing Values

Reviewed dataset for missing values across key fields.

### Duplicate User IDs

Verified that user identifiers were unique and duplication id were removed.

### Group Count Validation

Confirmed user distribution across Control and Treatment groups.

### Binary Validation

Verified that binary fields contained only valid values (0 or 1).

### Revenue Outlier Review

Reviewed revenue distribution for unusual values.

### Segment Distribution Review

Compared region, device type, traffic source, and plan type distributions across experiment groups.

---

## Experiment Analysis Approach

The experiment compared Control and Treatment groups across key business metrics:

* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate
* Paid Conversion Rate
* Average Revenue Per User
* Refund Rate
* Support Ticket Rate
* Engagement Score
* Days To Convert

Segment-level analysis was also performed using:

* Region
* Device Type
* Traffic Source

---

## Experiment Results Summary

| Metric                     | Control | Treatment |
| -------------------------- | ------- | --------- |
| User Count                 | 690     | 710       |
| Landing Page Visit Rate    | 64%     | 72%       |
| Trial Start Rate           | 25%     | 29%       |
| Onboarding Completion Rate | 15.7%   | 21.1%     |
| Paid Conversion Rate       | 3%      | 7%        |
| Average Revenue Per User   | 51.97   | 54.25     |
| Refund Rate                | 0.0%    | 0.4%      |
| Support Ticket Rate        | 14.78%  | 24.79%    |
| Average Engagement Score   | 57.03   | 62.94     |
| Average Days To Convert    | 8.86    | 6.40      |

---

## Hypothesis Test Summary

### Null Hypothesis (H0)

Treatment Conversion Rate = Control Conversion Rate

### Alternate Hypothesis (H1)

Treatment Conversion Rate ≠ Control Conversion Rate

### Statistical Test

Two-Sample t-Test Assuming Unequal Variances

### Significance Level

0.05

### Result

P-value = 0.0010

### Decision

Reject the Null Hypothesis

### Interpretation

The Treatment group achieved a statistically significant improvement in Paid Conversion Rate compared to the Control group.

---

## Guardrail Metrics Considered

### Refund Rate

Increased slightly from 0.0% to 0.4%.

### Support Ticket Rate

Increased from 9% to 16%.

### Engagement Score

Improved from 57.03 to 62.94.

### Days To Convert

Improved from 8.86 days to 6.40 days.

Overall, the positive business impact outweighed the identified risks.

---

## Segment Analysis Summary

### Region

Treatment generated more conversions across all regions.

### Device Type

Treatment improved conversion rates across Desktop, Mobile, and Tablet users.

### Traffic Source

Treatment increased engagement scores across all major acquisition channels.

---

## Final Recommendation

### Launch With Monitoring

The Treatment experience delivered a significant improvement in Paid Conversion Rate while also improving engagement and reducing conversion time.

Although support ticket volume increased, the overall business impact remains positive.

The Treatment experience should be launched to all users while monitoring support ticket volume, refund behavior, and revenue quality.

---

## Assumptions and Limitations

* Long-term retention was not measured.
* Revenue quality requires ongoing monitoring.
* Results are based on the experiment period only.
* Future user behavior may differ after full rollout.

---

## Screenshots Included

* summary_metrics.png
* hypothesis_test_output.png
* kpi_tree_preview.png
