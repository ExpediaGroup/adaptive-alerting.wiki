- [Traffic data: EWMA vs PEWMA](#traffic-data-ewma-vs-pewma)
- [Traffic data: PEWMA variants](#traffic-data-pewma-variants)
- [Random walk data: EWMA vs PEWMA](#random-walk-data-ewma-vs-pewma)

These are charts for sample pipelines from the `samples` module. We'll add other samples here as we create them.

You can run the samples without having to configure anything.

# Traffic data: EWMA vs PEWMA

[[images/traffic-ewma-v-pewma.png]]

This compares the EWMA and PEWMA algorithms for some building traffic data. See [Probabilistic Reasoning for Streaming Anomaly Detection](https://www.ll.mit.edu/mission/cybersec/publications/publication-files/full_papers/2012_08_05_Carter_IEEESSP_FP.pdf) for more information on these algorithms.

# Traffic data: PEWMA variants

[[images/traffic-pewma-variants.png]]

This compares three PEWMA variants (different alpha values) for the same traffic dataset.

# Random walk data: EWMA vs PEWMA

[[images/rwalk-ewma-v-pewma.png]]

This compares EWMA and PEWMA on a random walk time series.
