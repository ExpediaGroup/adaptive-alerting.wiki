- [Current anomaly detection algorithms](#current-anomaly-detection-algorithms)

# Current anomaly detection algorithms

## Constant threshold

Applies user-selected constant thresholds to a given time series. One threshold is for weak anomalies and the other is for strong anomalies. It is similar to [Seyren](https://github.com/scobal/seyren) in this respect.

Currently the constant threshold detector is single-tailed, meaning that the detector checks for values that are too low (left-tailed) or too high (right-tailed), but not both. We'll enhance the detector to allow two-tailed checks at some point.

## Exponentially Weighted Moving Average (EWMA)

## Probabilistic Exponentially Weighted Moving Average (PEWMA)
