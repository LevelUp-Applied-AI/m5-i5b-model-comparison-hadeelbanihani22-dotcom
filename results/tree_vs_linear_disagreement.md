# Tree vs. Linear Disagreement Analysis

## Sample Details

- **Test-set index:** 4060
- **True label:** 0
- **RF predicted P(churn=1):** 0.5998<!-- test value=predicted احسن لانها اقرب لل 1> --> 
- **LR predicted P(churn=1):** 0.1700
- **Probability difference:** 0.4299

## Feature Values

- **tenure:** 36.0
- **monthly_charges:** 20.0
- **total_charges:** 1077.33
- **num_support_calls:** 2.0
- **senior_citizen:** 0.0
- **has_partner:** 0.0
- **has_dependents:** 0.0
- **contract_months:** 1.0

## Structural Explanation

<!-- Write 2-3 sentences explaining WHY these models disagree on this
     sample. Point to a specific feature interaction, non-monotonic
     relationship, or threshold effect the tree captured that the
     linear model could not. -->

The two models disagree because logistic regression applies a linear combination of the features, while the random forest can capture non-linear threshold effects and feature interactions. In this sample, the combination of a short contract length (contract_months = 1) together with no partner/dependents and moderate support calls likely triggered a higher churn risk in the tree-based model, even though the overall charges and tenure did not push the linear model toward a high probability. This shows how the random forest can detect localized risk patterns that logistic regression may smooth out into a lower score.