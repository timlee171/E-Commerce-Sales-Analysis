# E-commerce Customer Segmentation & Revenue Analysis

An end-to-end analysis of an online retail transaction dataset: exploratory data analysis, RFM (Recency, Frequency, Monetary) customer segmentation with K-means clustering, and segment-level business recommendations. The outputs feed a Power BI dashboard.

This is an independent portfolio project built on a public dataset. It is an analysis, not a deployed business system, so the recommendations are proposals to test rather than results from a live campaign.

![Sales dashboard](sales_report.jpg)

[Interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmEyM2ZlNmUtM2Q2OC00OThhLWFlMmMtMWE1MzVlNDZhNTM3IiwidCI6IjlkZGFhY2ExLTM4OWYtNGNiMS1hMTEzLTA4MWJlNmNjMjVmYyIsImMiOjZ9)

---

## Key Results

All figures come from the notebooks and output files in this repository.

| Metric | Value |
|---|---|
| Raw transaction rows | 541,909 |
| Valid sales rows (after cleaning) | 530,104 |
| Total valid sales revenue (all rows) | £10,666,685 |
| Identified customers (CustomerID present) | 4,338 |
| Revenue from identified customers | £8,911,408 |
| Customers with more than one order | 65.6% |
| Top 10% of customers' share of revenue | 61.3% |
| UK share of total sales | 84.6% |

**Segment summary (identified customers only):**

| Segment | Customers | % of customers | Revenue | % of revenue | Avg. recency (days) | Avg. orders |
|---|---:|---:|---:|---:|---:|---:|
| Champions | 343 | 7.9% | £4,726,566 | 53.0% | 12 | 20.6 |
| Loyal Customers | 944 | 21.8% | £2,047,471 | 23.0% | 19 | 5.8 |
| Dormant High-Value Customers | 1,015 | 23.4% | £1,477,808 | 16.6% | 104 | 3.1 |
| Occasional Buyers | 851 | 19.6% | £331,076 | 3.7% | 28 | 1.6 |
| Hibernating | 1,185 | 27.3% | £328,488 | 3.7% | 211 | 1.2 |

A small group drives most of the revenue. Champions are 7.9% of identified customers and bring in 53% of their revenue. Dormant High-Value Customers have spent heavily in the past but have not bought recently, which makes them the clearest win-back target.

---

## Dataset

- **Source:** Online retail transactions, December 2010 to 2011 (public dataset; the original download link should be added here).
- **Raw size:** 541,909 line items across 25,900 invoices, with columns for invoice, product code, description, quantity, invoice date, unit price, customer ID, and country.

**Cleaning rules** (applied in `EDA.ipynb`):

- Removed rows with no `CustomerID` (about 24.9% of rows), since they cannot be attributed to a customer. Their revenue is included in the total-sales figure above but excluded from the segmentation.
- Excluded cancelled invoices (invoice numbers starting with `C`, about 1.7% of rows).
- Kept only rows with positive quantity and unit price.
- Removed non-product charges (postage, bank charges, manual adjustments) from product-level analysis.
- Filled missing product descriptions from the most common description for each product code.

**Revenue** is calculated as `Quantity × UnitPrice`.

---

## Methodology

### 1. Exploratory Data Analysis (`EDA.ipynb`)

- Data validation and cleaning, with cancellation and invalid-transaction checks
- Monthly revenue and order-volume trends (revenue and orders peak in November 2011, and the increase is driven mainly by order volume)
- Product performance by quantity and by revenue, with revenue concentrated in a small set of products
- Geographic breakdown (the UK accounts for most sales, with the Netherlands, Ireland, Germany, and France next)

### 2. RFM Segmentation (`customer_segmentation_rfm.ipynb`)

1. Build a customer-level table with recency (days since last purchase), frequency (number of orders), and monetary value (total spend).
2. Apply a log transform to reduce skew, then standardize the features.
3. Run K-means (`random_state=42`, `n_init=10`) and compare k = 2 to 8 using the elbow method and silhouette score.
4. Choose k = 5 for interpretability. The silhouette score is highest at k = 2, but two clusters are too coarse to act on.
5. Profile each cluster by its average RFM values and map it to a business segment.

The mapping from cluster number to segment name is set by hand after profiling (`cluster_to_segment` in the notebook). If the clustering is re-run and the cluster numbering changes, this mapping must be checked again.

---

## Business Recommendations

These are proposals based on the segment profiles. They have not been tested with real campaigns.

- **Champions:** Retain with a VIP or early-access program. They are a small group, so losing even a few matters.
- **Loyal Customers:** Cross-sell and bundle offers to raise spend per order.
- **Dormant High-Value Customers:** Run a win-back campaign. This is the largest pool of past high spenders who have gone quiet.
- **Occasional Buyers:** Low-cost incentives to encourage a second purchase.
- **Hibernating:** Low-cost reactivation, or deprioritize to save marketing spend.

---

## Repository Contents

| File | Description |
|---|---|
| `EDA.ipynb` | Cleaning, validation, and exploratory analysis |
| `customer_segmentation_rfm.ipynb` | RFM features, K-means clustering, and segment profiling |
| `sales.csv` | Cleaned transaction-level data (valid sales rows) |
| `customer_with_segment.csv` | Customer-level RFM metrics and assigned segment |
| `rfm_dataset.csv` | Transaction-level table used for RFM calculations |
| `sales_report.jpg` | Dashboard screenshot |
| `Sales Report.pdf` | Exported sales report |

---

## How to Run

1. Download the source dataset and save it as `data.csv` in the project folder.
2. Install the dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Run `EDA.ipynb` first. It produces the cleaned files.
4. Run `customer_segmentation_rfm.ipynb` to produce the segment outputs.

`EDA.ipynb` was written in Google Colab and saves to a Google Drive path, so update the paths to match your setup.

---

## Tools

Python (pandas, NumPy, scikit-learn, matplotlib, seaborn), Jupyter / Google Colab, Power BI.

---

## Limitations

- **Single dataset.** The results describe one online retailer's transactions and may not apply to other markets.
- **No margin data.** Revenue is sales value, not profit. A segment with high revenue may have low margin.
- **Missing customer IDs.** About a quarter of revenue comes from rows without a customer ID and is excluded from segment figures.
- **Retention is not modeled.** RFM describes past behavior. It does not predict who will churn.
- **Recommendations are untested.** The impact of any campaign would need an A/B test to confirm.

## Possible Next Steps

- Cohort retention analysis by first-purchase month
- A model predicting repeat purchase within 90 days, with a held-out evaluation
- Sensitivity check of the segmentation to k and to the RFM weighting
