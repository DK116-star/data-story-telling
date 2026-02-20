# data-story-telling
Hypothesis Testing – Customer Purchasing Behavior
Business Objective

To determine whether there is a statistically significant difference in average purchase quantity between UK and Non-UK customers.

Hypothesis

Null Hypothesis (H₀):
There is no significant difference in mean quantity purchased.

Alternative Hypothesis (H₁):
There is a significant difference in mean quantity purchased.

Significance Level: α = 0.05

Statistical Method

Independent Sample T-Test (Welch’s T-Test) was used to compare means of two independent groups.

Python library used: scipy.stats.ttest_ind()

Descriptive Statistics

UK Mean Quantity: 8.61
Non-UK Mean Quantity: 19.66

Test Results

T-Statistic: -28.29
P-Value: 8.21 × 10⁻¹⁷⁶

Conclusion

Since the p-value is significantly less than 0.05, we reject the null hypothesis.

There is a statistically significant difference in purchasing behavior between UK and Non-UK customers.

Non-UK customers purchase substantially higher quantities per transaction.

Business Implications

International markets require higher inventory allocation

UK market may benefit from bundle promotions

Regional pricing strategies should be optimized
