- [Current anomaly detection algorithms](#current-anomaly-detection-algorithms)

# Current anomaly detection algorithms

## Constant threshold

Applies user-selected constant thresholds to a given time series. One threshold is for weak anomalies and the other is for strong anomalies. It is similar to [Seyren](https://github.com/scobal/seyren) in this respect.

Currently the constant threshold detector is single-tailed, meaning that the detector checks for values that are too low (left-tailed) or too high (right-tailed), but not both. We'll enhance the detector to allow two-tailed checks at some point.

## Exponentially Weighted Moving Average (EWMA)

The EWMA model is a weighted sum of the current observation on the one hand and the aggregation of all historical observations on the other. The model has a single parameter _alpha_ in the range [0, 1] that determines the relative weight to put on current vs. historical values. Placing more weight on the current observation makes the model more responsive to changes but more prone to overfitting.

See https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average.

## Probabilistic Exponentially Weighted Moving Average (PEWMA)

The PEWMA model is a modified version of the EWMA model. The model estimates the probability of a given observation (based on assuming normally distributed residuals and a running estimate of the variance) and then downweights unlikely observations. A second parameter _beta_ in the range [0, 1] controls the extent of the downweighting. PEWMA reduces to EWMA when the _beta_ is 0.