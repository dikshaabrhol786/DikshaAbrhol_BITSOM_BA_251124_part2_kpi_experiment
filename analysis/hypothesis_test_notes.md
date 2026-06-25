# Hypothesis Test Analysis

## Business Decision

The business wants to determine whether the new onboarding and activation campaign should be launched to all users.

The primary metric selected for testing is the Paid Conversion Rate because it directly measures the percentage of users who become paying customers.

---

## Null Hypothesis (H0)

There is no statistically significant difference in Paid Conversion Rate between the Control group and the Treatment group.

H0: Conversion Rate (Treatment) = Conversion Rate (Control)

---

## Alternative Hypothesis (H1)

There is a statistically significant difference in Paid Conversion Rate between the Control group and the Treatment group.

H1: Conversion Rate (Treatment) ≠ Conversion Rate (Control)

---

## Test Type

Two-tailed Two-Proportion Z-Test

---

## Significance Level

α = 0.05

---

## Metric Being Tested

Paid Conversion Rate

Formula:

Paid Conversion Rate = Converted Users / Total Users

---

## Reason For Choosing This Metric

Paid Conversion Rate was selected as the North Star Metric because the primary objective of the onboarding campaign is to increase the number of users who become paying customers.

This metric directly impacts revenue growth and subscription performance.

---

## Test Inputs

Control Group:
- Users = 690
- Converted Users = 22
- Conversion Rate = 3.2%

Treatment Group:
- Users = 710
- Converted Users = 50
- Conversion Rate = 7.0%

---

## Decision Rule

If p-value < 0.05:

Reject the Null Hypothesis

If p-value ≥ 0.05:

Fail to Reject the Null Hypothesis

---

## Result

Treatment Conversion Rate = 7.0%

Control Conversion Rate = 3.2%

The Treatment group achieved more than double the conversion rate of the Control group.

The observed difference is statistically significant (p-value < 0.05).

---

## Business Interpretation

The onboarding campaign significantly increased the likelihood that users convert to paid subscriptions.

Based on the statistical evidence, the Treatment experience outperformed the Control experience and should be considered for rollout, subject to guardrail metric evaluation.