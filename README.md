# Digital Marketing Conversion Analysis
**Author:** Sohely Das | The Manhattan Project

## Problem statement
Analyze recorded conversion, campaign channel efficiency, customer engagement and purchase history using the supplied digital marketing dataset.

## Workflow
Data audit, cleaning and derived features, univariate, bivariate, multivariate and cumulative EDA, hypothesis tests with Holm adjustment, and business recommendations.

## Actual findings
- 8,000 customers; 7,012 converted and 988 not converted. Actual conversion rate: 87.65%.
- Median income: USD 84,926.50; median recorded spend: USD 5,013.44.
- Mean supplied ConversionRate: 10.44% (distinct from the actual binary conversion rate).
- Highest observed conversion channel: Referral (88.31%); lowest recorded spend-per-converted-record proxy: PPC (USD 5,612.07).
- Highest recorded total spend channel: Referral; highest observed conversion campaign type: Conversion (93.36%).
- Channel association Holm p: 1; campaign type Holm p: 2.38e-17. Descriptive rankings are not proof of superiority.
- 1,818 rows have undefined or inconsistent CTOR; 6,182 valid ratios retained for CTOR analysis.
- Largest absolute tested effect (different effect metrics are not directly comparable): EngagementIndex: converted vs non-converted; rank-biserial = 0.267.

## Recommendations
1. Treat Referral and PPC as hypotheses for controlled channel experiments, not automatic budget reallocations; use incremental conversions, confidence intervals and consistent spend attribution.
2. Test creative and landing-page improvements using engagement features that show material associations; measure actual outcomes on held-out randomized campaign groups.
3. Repair email opens/clicks denominator definitions before relying on CTOR; verify email delivery and tracking windows.
4. Track customer journey events with timestamps, impressions, clicks, order revenue and acquisition costs so funnel progression, actual ROI and incrementality become measurable.
5. Use aggregate income and age summaries for descriptive fairness and accessibility checks; avoid discriminatory individualized targeting.
6. Review class imbalance and outcome/metric timing before using these data for prediction; ConversionRate may reflect contemporaneous or post-outcome information.

## Limitations
Data are academic and not verified market performance. No timestamps, transaction revenue, impression/click denominators or campaign IDs are available; actual ROI, monthly trends, bounce rates and causal campaign effects cannot be established. Spend may be repeated across customer records, so summed spend and spend per conversion are proxies rather than audited campaign costs. The engagement index weights and segmentation thresholds are illustrative. Confidential platform/tool fields are constant placeholders.

## Reproduce
Open Digital_Marketing_Conversion_Analysis.ipynb in Google Colab, upload digital_marketing_campaign_dataset.csv and select Runtime > Run all. Results and figures regenerate automatically. Dependencies: pandas, numpy, scipy, matplotlib and seaborn.
