# Comparing classifiers for bank marketing

This project compares classifiers for prioritizing calls to clients who may subscribe to a term deposit. The [completed notebook](./bank_marketing_analysis.ipynb) contains the analysis, visualizations, model comparisons, interpretations, and recommendations.

## Findings

- The data contains 41,188 contacts; about 11.3% subscribed. A majority-class baseline achieves 88.7% accuracy while identifying none of the subscribers.
- Using average precision (AP) in training cross-validation, the decision tree was selected. Its test AP was 0.209, compared with 0.113 for the dummy baseline. At its default threshold, it identified 4.5% of subscribers, with 44.2% precision.
- In an illustrative top-10% review group ranked by the selected model, 24.6% subscribed versus 11.3% overall. This is a historical association, not evidence that calling caused subscriptions.
- A practical next step is to agree on call capacity and costs, tune the decision threshold using validation data, and test the approach on a later campaign and in a randomized pilot.

All four models use the same stratified 10,000-row training subset and the same full test set. The analysis uses the starter's seven client-information features and excludes call duration, which is not known before the call. Repeated clients and time effects may influence a random split, and the historical data may not represent future campaigns.

## Run the notebook

Open [bank_marketing_analysis.ipynb](./bank_marketing_analysis.ipynb) from this directory and run all cells with a Python kernel. The local data is in [data/](./data/); the notebook expects `data/bank-additional-full.csv`. Required packages are `pandas`, `numpy`, `seaborn`, `matplotlib`, `scipy`, `scikit-learn`, `ipython`, and Jupyter. The saved run used Python 3.14 and scikit-learn 1.9.1; timings vary by machine.

Dataset source: [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). Citation: Moro, Cortez and Rita (2014), [A Data-Driven Approach to Predict the Success of Bank Telemarketing](https://doi.org/10.1016/j.dss.2014.03.001).
