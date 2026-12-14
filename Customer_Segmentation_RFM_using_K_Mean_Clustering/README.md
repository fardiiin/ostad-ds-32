# Customer segmentation with RFM and K-Means

**Python · pandas · scikit-learn · Matplotlib**

[Open the notebook](Customer_Segmentation_RFM_using_K_Mean_Clustering.ipynb) · [External CSV source](https://1drv.ms/u/s!AjANy4XO2a1MsE3MZaNF78Kntr7d?e=QYawXJ)

I grouped **4,372 customers** by how recently they transacted, how often they appeared on invoices and how much they spent. The aim was to identify groups that might benefit from different retention strategies.

## What the model found

The saved run produced three groups. Each metric below is an average per customer within that group.

| Segment | Customers | Days since last invoice | Invoices | Net spend |
| --- | ---: | ---: | ---: | ---: |
| Gold | 23 | 5.1 | 86.9 | 81,835.86 |
| Silver | 3,239 | 38.9 | 5.6 | 1,823.73 |
| General | 1,110 | 244.9 | 1.9 | 460.15 |

**Gold contains just 23 customers.** I’d review those accounts individually for unusually large orders or returns before designing a loyalty offer. Silver is the largest group and a candidate for a repeat-purchase test. General customers averaged about eight months since their last invoice, making them a possible audience for a win-back test.

## From invoices to segments

1. **Build one row per customer.** The input has 541,909 transaction rows. I calculated recency in whole days relative to the latest invoice on 9 December 2011, counted distinct invoice numbers and summed `Quantity × UnitPrice` for monetary value.
2. **Standardize the features.** I used `StandardScaler` so the larger numerical range of spending would not dominate the distance calculation.
3. **Compare cluster counts.** I plotted within-cluster squared distances for one through nine clusters. The elbow suggested three or four groups. I chose three and named them after comparing their average profiles.
4. **Look up a customer.** The final cell lets you enter an ID to retrieve its assigned group. In the saved run, `18282` returned Silver. Enter `stop` to exit.

## Interpretation and reproducibility

The notebook retains cancellations. A reversal can reduce net spend to zero while still contributing an invoice and affecting recency. Customer `12346` illustrates this in the notebook. The segments describe recorded invoice activity, including reversals.

The notebook fits K-Means without a fixed random seed and assigns names by cluster number. **Check the cluster means before applying the names on a new run.** Cluster numbers can switch, and membership can change.

## Run locally

The notebook includes saved outputs. To rerun it, obtain the CSV from the source linked above and save it as `OnlineRetail.csv` beside the notebook. The CSV is hosted separately.

From this project directory, run the following commands in a Python environment.

```sh
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
jupyter lab Customer_Segmentation_RFM_using_K_Mean_Clustering.ipynb
```

Run the cells in order. Review the cluster summary before running the naming function and interactive lookup.

---

[Fardin Islam Mahin](https://fardiiin.github.io/) · [More projects](https://fardiiin.github.io/#work)
