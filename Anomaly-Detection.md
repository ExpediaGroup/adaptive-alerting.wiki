- [Anomaly Detection overview](#anomaly-detection-overview)
  - [Metric Router](#metric-router)
  - [Anomaly Detectors](#anomaly-detectors)
  - [Anomaly Detection Models](#anomaly-detection-models)
  - [Anomaly Validators](#anomaly-validators)
  - [Performance Monitor for Anomaly Detection Models](#performance-monitor-for-anomaly-detection-models)
- [List of anomaly detection models](#list-of-anomaly-detection-models)
  - [Constant threshold](#constant-threshold)
  - [Exponentially Weighted Moving Average](#exponentially-weighted-moving-average)
  - [Probabilistic Exponentially Weighted Moving Average](#probabilistic-exponentially-weighted-moving-average)
- [List of model evaluators](#list-of-model-evaluators)
  - [Root mean square error](#root-mean-square-error)
- [Future models and evalutators](#future-models-and-evaluators)

# Anomaly Detection overview

[[images/arch-anomaly-detection.png]]

## Metric Router

The Metric Router is the entrypoint into the Anomaly Detection system. When a metric point arrives, the Metric Router resolves it to its corresponding model (or models in competitive scenarios) and sends the metric point to that model. The Metric Router uses the Model Service to get mapping information.

## Anomaly Detectors

The anomaly detectors are the heart of the Anomaly Detection system. Their job is to quickly classify each incoming metric point as _normal_, a _weak anomaly_ or a _strong anomaly_, and then forward the classified metric point downstream for further analysis.

## Anomaly Detection Models

Each anomaly detector is backed by an anomaly detection model. Some of these models are simple filters, such as constant thresholds, EWMA, PEWMA and CUSUM. Other models, such as LSTM or Random Cut Forests, are trained offline using machine learning techniques. Each detector knows how to load its model from a model repository.

## Anomaly Validators

Anomaly validators aim to limit the number of false positives, which are an Achilles' heel for many monitoring systems. This is a major concern for us since our goal is to scale to millions of metrics.

The idea behind anomaly validators is to do a second pass on classifications that the anomaly detectors generate. This pass is a slower but more careful pass. Here's roughly the logic involved:

- First, validation isn't for every metric. In general it's more useful for higher-level business and possibly application metrics, like sales funnel KPIs. So if the metric isn't that, then the alert simply passes through. (We may need to limit these to strong anomalies.)
- Otherwise, there are three possibilities:
  - Anomaly Detection classified the metric point as _normal_. We drop it.
  - Anomaly Detection classified the metric point as a _weak anomaly_. We look for corroborating evidence, and pass the metric point along if and only if we find at least one piece of corroborating evidence. We attach the evidence to the alert.
  - Anomaly Detection classified the metric point as a _strong anomaly_. We look for corroborating evidence, and then pass the metric point along, even if we found no corroborating evidence. We attach whatever evidence we find to the alert.

Weak anomalies are therefore the most interesting case, because they're the case where we have to try to distinguish between noise and true anomalies. We want to alert on anomalies but not on noise.

[[images/normal-noise-anomaly.png]]

(Adapted from a figure in _Outlier Analysis_ by Charu C. Aggarwal (Springer).)

Regarding the corroborating evidence, there are at least a couple of types:

- Ideally, we can find evidence related to the cause of the problem. For example, if the issue is a drop in hotel bookings, then we'd look for evidence that the supporting applications are having problems.
- Additionally, if we see other closely-related metrics behaving in the same way, that would count as evidence even if we're not sure about the cause. Suppose that we see a drop in North American flight bookings. If we see the same thing with respect to European flight bookings, then that would suggest that the drops are real.

## Performance Monitor for Anomaly Detection Models

Some anomaly detection models grow "stale" over time. This happens for example with the time series has an underlying trend that has changed since the last model build, or when the model has some other characteristic (like seasonality) that has evolved since that build.

Typically such models have a regular rebuild schedule to avoid problems like this. However, we also have a Performance Monitor that applies standard measures like [RMSE](https://en.wikipedia.org/wiki/Root-mean-square_deviation) and [sMAPE](https://en.wikipedia.org/wiki/Symmetric_mean_absolute_percentage_error) to detect when a model's fit goes bad. The Performance Monitor can then schedule a rebuild.

# List of anomaly detection models

## Constant threshold

Applies user-selected constant thresholds to a given time series. One threshold is for weak anomalies and the other is for strong anomalies. It is similar to [Seyren](https://github.com/scobal/seyren) in this respect.

Currently the constant threshold detector is single-tailed, meaning that the detector checks for values that are too low (left-tailed) or too high (right-tailed), but not both. We'll enhance the detector to allow two-tailed checks at some point.

## Exponentially Weighted Moving Average

The Exponentially Weighted Moving Average (EWMA) model is a weighted sum of the current observation on the one hand and the aggregation of all historical observations on the other. The model has a single parameter _alpha_ in the range [0, 1] that determines the relative weight to put on current vs. historical values. Placing more weight on the current observation makes the model more responsive to changes but more prone to overfitting.

[[images/traffic-ewma.png]]

See https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average.

## Probabilistic Exponentially Weighted Moving Average

The PEWMA model is a modified version of the EWMA model. The model estimates the probability of a given observation (based on assuming normally distributed residuals and a running estimate of the variance) and then downweights unlikely observations. A second parameter _beta_ in the range [0, 1] controls the extent of the downweighting. PEWMA reduces to EWMA when the _beta_ is 0.

[[images/traffic-pewma.png]]

See https://www.ll.mit.edu/mission/cybersec/publications/publication-files/full_papers/2012_08_05_Carter_IEEESSP_FP.pdf for more information on PEWMA (and EWMA for that matter).

# List of model evaluators

## Root mean square error

Root mean square error (RMSE) takes the sum of the squared errors, and then takes the square root to get the result back in the same scale as the errors. See https://en.wikipedia.org/wiki/Root-mean-square_deviation.

# Future models and evaluators

These are anomaly detection algorithms we're interested in incorporating:

- [Cumulative Sum (CUSUM)](https://www.measurementlab.net/publications/CUSUMAnomalyDetection.pdf)
- Random Cut Forest
  - [Robust Random Cut Forest Based Anomaly Detection On Streams](http://proceedings.mlr.press/v48/guha16.pdf)
  - [Use the built-in Amazon SageMaker Random Cut Forest algorithm for anomaly detection](https://aws.amazon.com/blogs/machine-learning/use-the-built-in-amazon-sagemaker-random-cut-forest-algorithm-for-anomaly-detection/)
- [Twitter Seasonal Hybrid ESD](https://github.com/twitter/AnomalyDetection)
- LSTM with autoencoders
  - [Engineering Extreme Event Forecasting at Uber with Recurrent Neural Networks](https://eng.uber.com/neural-networks/)
  - [Long Short Term Memory Networks for Anomaly Detection in Time Series](https://www.elen.ucl.ac.be/Proceedings/esann/esannpdf/es2015-56.pdf)
  - [How do I use LSTM Networks for time-series anomaly detection?](https://www.quora.com/How-do-I-use-LSTM-Networks-for-time-series-anomaly-detection)
- [Aquila](https://techblog.expedia.com/2016/07/28/applying-data-science-to-monitoring/), based on [Seasonal Trend Decomposition Using Loess](https://otexts.org/fpp2/stl.html)

Here are some model evaluators we're interested in:

- [MAPE](https://en.wikipedia.org/wiki/Mean_absolute_percentage_error) - Maybe. Has some serious problems.
- [MASE](https://en.wikipedia.org/wiki/Mean_Absolute_Scaled_Error)
- [sMAPE](https://en.wikipedia.org/wiki/Symmetric_mean_absolute_percentage_error)
