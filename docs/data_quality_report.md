# ScienceLabs DA01 — Data Quality and Preliminary EDA Report

**Project:** Fintech Payment Performance and Merchant Intelligence  
**Dataset:** Nigerian Banking Retail Transactions  
**Source:** Electric Sheep Africa — Hugging Face  
**Sample size:** 100,000 rows  
**Analysis period represented:** January 2023 – December 2024  
**Status:** Preliminary inspection and exploratory analysis

---

## 1. Purpose of the audit

The purpose of this assessment was to inspect the dataset's structure, identify missing values, examine data consistency, understand the distribution of important variables and determine whether the dataset is suitable for further cleaning and SQL-based analysis.

The assessment was conducted using Python and Pandas, with preliminary observations also made through Excel.

The original dataset was preserved during this stage. No records or columns were permanently removed.

## 2. Dataset structure

The sample contains:

- **100,000 records**
- **16 columns**
- Transaction timestamps spanning January 2023 to December 2024.
- Financial values represented in Nigerian Naira (NGN).

The columns cover transaction identifiers, customer and account information, transaction amounts, payment channels, merchant information, geographical information, device identifiers and transaction outcomes.

## 3. Missing-value assessment

The missing-value assessment produced the following results:

| Column | Missing records | Missing percentage |
|---|---:|---:|
| merchant_category_code | 59,892 | 59.89% |
| merchant_name | 59,892 | 59.89% |
| device_id | 54,865 | 54.86% |
| All other columns | 0 | 0% |

### Observations

1. Merchant names and merchant category codes have identical missing-value counts.
2. Device identifiers are missing in approximately 54.86% of the sample.
3. Transaction identifiers, account identifiers, customer identifiers, timestamps, transaction amounts, transaction types, channels and statuses have no missing values in the sample.

A cross-tabulation confirmed that every record with a missing merchant name also has a missing merchant category code, and vice versa.

**Implication:** Merchant-related analysis currently covers only the 40,108 records with available merchant information. The remaining 59,892 records should not automatically be discarded because they may still be useful for channel, transaction-status, geographical and financial analysis.

Device identifiers also require further investigation before deciding how to handle their missing values.

## 4. Duplicate and identifier assessment

The following checks were conducted:

| Assessment | Result |
|---|---|
| Exact duplicate records | 0 |
| Repeated transaction IDs | 0 |
| Missing transaction IDs | 0 |
| Unique transaction IDs | 100,000 |

The transaction ID appears to function as a unique identifier within the sample.

An additional relationship check between account and customer identifiers produced:

- Maximum distinct customers per account: 1
- Maximum distinct accounts per customer: 1

This indicates a one-to-one account/customer mapping within the inspected sample.

These results should be revalidated against the full source dataset before being treated as properties of the entire dataset.

## 5. Column consistency and geographical assessment

The dataset contains two geographical columns:

- `location_lga`
- `location_state`

An initial inspection suggested that the two columns contained the same geographical names, with the `location_lga` values carrying an additional `LGA` suffix.

After removing the suffix and comparing the normalized values, the result was:

**Rows where normalized LGA and state differ: 0**

The unique geographical values and their transaction counts also matched.

**Decision:** `location_lga` is redundant within the inspected sample. The cleaned analytical dataset should retain `location_state` and exclude `location_lga`.

The original raw dataset should remain unchanged, and this decision should be documented as a sample-level finding.

## 6. Descriptive statistical assessment

The financial columns produced the following descriptive statistics:

| Measure | Transaction amount (NGN) | Balance before (NGN) | Balance after (NGN) |
|---|---:|---:|---:|
| Mean | 66,231.27 | 337,359.25 | 336,157.89 |
| Minimum | 100 | 4,906.74 | 0 |
| Median | 13,300 | 187,776.26 | 182,506.64 |
| 75th percentile | 44,800 | 404,937.34 | 412,077.22 |
| Maximum | 5,000,000 | 14,879,436.33 | 14,820,636.33 |
| Standard deviation | 233,857.45 | 460,071.47 | 480,562.54 |

### Observations

- The mean transaction amount is substantially higher than the median.
- The maximum transaction amount is considerably higher than the 75th percentile.
- These results suggest a positively skewed transaction amount distribution, with some relatively large transactions influencing the mean.
- The minimum recorded balance after a transaction is zero.

A zero closing balance should not automatically be treated as an error. Its validity requires further examination against the transaction amount, transaction type and balance movement.

## 7. Categorical variable assessment

### Transaction type

| Transaction type | Count | Percentage |
|---|---:|---:|
| Debit | 65,021 | 65.02% |
| Credit | 34,979 | 34.98% |

Debit transactions account for the larger proportion of the sample.

### Payment channel

| Channel | Count | Percentage |
|---|---:|---:|
| Mobile | 34,963 | 34.96% |
| POS | 29,936 | 29.94% |
| ATM | 19,935 | 19.93% |
| Web | 10,172 | 10.17% |
| Branch | 3,017 | 3.02% |
| USSD | 1,456 | 1.46% |
| Agent | 521 | 0.52% |

Mobile recorded the highest transaction volume, followed by POS and ATM.

This describes transaction frequency only. Transaction values and failure rates by channel require separate analysis.

### Transaction status

| Status | Count | Percentage |
|---|---:|---:|
| Success | 92,016 | 92.02% |
| Failed | 6,991 | 6.99% |
| Pending | 811 | 0.81% |
| Reversed | 182 | 0.18% |

Successful transactions account for the majority of the sample.

Pending and reversed transactions remain separate categories and should not be combined with failed transactions without a clearly defined business reason.

## 8. Merchant assessment

The sample contains 44 distinct non-missing merchant names.

The most frequently recorded merchant names include:

| Merchant | Transaction count |
|---|---:|
| Shoprite | 2,150 |
| 9mobile | 2,087 |
| Glo | 2,080 |
| MTN | 2,054 |
| Airtel | 2,011 |
| Spar | 1,534 |
| Ebeano | 1,531 |
| Grand Square | 1,493 |

Shoprite has the highest transaction count among the individual named merchants in the sample.

Telecommunications merchants collectively appear to have a substantial transaction volume. However, the segment-level ranking still requires formal aggregation.

### Merchant category code assessment

The merchant category code field contains 13 non-missing code values, plus missing values.

The observed distribution is:

| MCC | Transaction count |
|---|---:|
| 4814 | 8,232 |
| 5411 | 6,073 |
| 5812 | 4,648 |
| 5541 | 3,960 |
| 4900 | 3,189 |
| 4899 | 2,458 |
| 5651 | 1,998 |
| 5814 | 1,981 |
| 5999 | 1,980 |
| 5732 | 1,587 |
| 5311 | 1,237 |
| 5912 | 1,185 |
| 5499 | 791 |
| 7523 | 789 |

The MCC-to-merchant inspection showed that individual codes correspond to multiple merchant names, with between two and five distinct merchant names per non-missing code.

This means MCC values are better treated as merchant classification codes rather than unique merchant identifiers.

The merchant category codes and merchant names are also missing together in all 59,892 records where merchant information is unavailable.

**Outstanding work:** Establish a consistent MCC-to-category mapping and aggregate transaction counts and values by merchant segment. The preliminary Excel observation that telecommunications has the highest transaction volume should be validated through this aggregation.

## 9. Preliminary data quality decisions

| Finding | Proposed action | Current status |
|---|---|---|
| Redundant geographical columns | Retain `location_state`; exclude `location_lga` from cleaned copy | Supported by sample comparison |
| Missing merchant information | Preserve missing values and investigate their analytical implications | Pending |
| Missing device identifiers | Investigate missingness before deciding on treatment | Pending |
| Unique transaction IDs | Retain as transaction identifier | Supported by sample checks |
| Account/customer relationship | Retain both columns | Supported by sample checks |
| Zero closing balances | Investigate financial consistency before changing values | Pending |
| Merchant classification | Use MCC mapping where appropriate | Pending |
| Transaction amounts | Investigate distribution and extreme values | Pending |

## 10. Limitations

This assessment is based on a 100,000-row sample rather than the complete dataset.

The dataset is synthetic and should not be interpreted as actual transaction records or evidence of real Nigerian banking performance.

The findings describe the inspected sample. They should not automatically be generalised to the full dataset or real financial institutions.

The assessment has not yet established the causes of failed transactions, the reasons for missing merchant information or whether extreme financial values are erroneous.

## 11. Next stage

Before moving into SQL analysis, the next stage should complete:

1. MCC and merchant-name mapping.
2. Merchant segment classification.
3. Investigation of missing device and merchant information.
4. Financial consistency checks, particularly transaction amounts and balance movements.
5. Column-name standardisation and data type validation.
6. Validation of the cleaned dataset against the original sample.

**Expected output:** A documented, validated and analysis-ready dataset, accompanied by a data dictionary and cleaning log.