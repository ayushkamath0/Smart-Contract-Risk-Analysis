# Exploring smart-contract risk indicators

These Python notebooks examine flag frequency and co-occurrence. A flagged row is a screening signal, not a confirmed exploit.

## Two scopes of work

During my Web3 security externship I contributed to a shared Google document in which the cohort compiled approximately **10,000 smart-contract vulnerability records**. I used Python for exploratory analysis across roughly 30 risk categories.

The public notebooks identify a Webacy workbook as their input. The saved output shows **635 rows and 36 columns**, with **32 indicators** in the pairwise analysis. The relationship between this workbook and the collective document is undocumented. The cohort total describes the group's work. No private cohort document is included.

## Findings from the saved outputs

| Question | Method | Result |
| --- | --- | --- |
| Which flags occur frequently? | Count true values by column | 45 honeypot flags, 29 airdrop scam flags and 55 self-destruct flags among 635 rows |
| Which flags are associated? | Cross-tabulate each pair and compute the square root of uncorrected chi-square divided by the table total | Honeypot and modifiable anti-whale flags had an association magnitude of about 0.343 |
| How do three indicators group? | Encode external dependencies, airdrop scam and exploitation as binary features and cluster the rows | The saved cut at distance 5 yielded groups of 278, 162 and 195 rows |

The association statistic discards sign. It cannot establish direction or causation. The clustering notebook pairs Jaccard distances with Ward linkage, which assumes Euclidean geometry. The groups are exploratory. Check stability with average linkage for Jaccard distances before interpreting them.

## Reproducibility

1. Inspect [frequency and associations](frequency.ipynb) and [cluster exploration](ClusterAnalysis%20%281%29.ipynb) for the column names and saved results.
2. In Jupyter or Colab, install `pandas numpy matplotlib seaborn scipy openpyxl`. Use only an authorized workbook. Skip the download cells and point the Excel reads at your local copy.
3. Check boolean encoding, missing values, row count and column names. Run the cells in order, then compare true counts, the 32 by 32 association matrix and cluster sizes.

The repository does not bundle the original workbook or pin the environment. An independent rerun requires compatible library versions and access to the same input. No assumption about the prevalence of vulnerabilities across all contracts follows from this sample.
