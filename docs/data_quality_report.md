

# Data Quality Report

## 1. Preliminary Data Audit

### 1.1 Audit Scope

An initial audit was conducted using a sample of 101 records from the Nigerian Banking Retail Transactions dataset. The purpose of this review was to become familiar with the dataset’s structure and identify potential data-quality issues to investigate when the full dataset is available.

The observations below are preliminary. They describe the sample only and have not yet been confirmed against the complete dataset.

### 1.2 Initial Observations

| Area | Initial observation | What needs to be verified |
|---|---|---|
| Transaction amounts | Transaction values appeared unevenly distributed. Many values appeared to fall within a lower range, while some records showed much more extreme values. | Examine the full distribution, identify the minimum and maximum values, and investigate potential outliers. |
| Column names | Some column names appeared inconsistent, unclear, or vague. | Review the complete list of column names and determine whether standardization is needed. |
| Missing values | Missing values were observed in several columns. | Measure missing-value counts and percentages for each column in the full dataset. |
| Transaction IDs | Web and mobile records appeared to contain transaction IDs, while records from other channels appeared not to have them. | Confirm whether IDs are genuinely missing, use different fields, or follow different formats across channels. |
| Payment channels | Mobile appeared to have the highest transaction count in the sample. | Compare transaction counts and proportions by channel using the full dataset. |
| Merchant information | Some records appeared to have missing merchant entries. | Measure the extent of missing merchant information and check whether it is concentrated in particular channels or transaction outcomes. |

### 1.3 Limitations

This audit is based on a sample of 101 records and is not sufficient to establish the overall quality or distribution of the full dataset. The observations are therefore treated as items for further investigation rather than final conclusions.

No records have been removed, modified, or imputed at this stage. Data cleaning decisions will be made after the full dataset has been inspected and the identified issues have been measured.

