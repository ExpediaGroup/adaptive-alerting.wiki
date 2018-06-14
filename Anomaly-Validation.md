- [Anomaly Validation overview](#anomaly-validation-overview)
- [Anomaly Validation flow](#anomaly-validation-flow)
- [Anomaly Validation architecture](#anomaly-validation-architecture)
  - [Pre-filter](#pre-filter)
  - [Investigator Selector](#investigator-selector)
  - [Investigation Launcher](#investigation-launcher)
  - [Post-filter](#post-filter)

# Anomaly Validation overview

False positives are a major challenge for most monitoring systems. They force users to spend time validating individual alerts, which is too much work. This leads to missed alerts and a less useful monitoring system.

One important strategy for dealing with false positives is to use accurate anomaly detection models. The time series models should be accurate, and the mapping of outlier scores to outlier classifications should also be accurate. This is the domain of the [Anomaly Detection](Anomaly-Detection) module.

Unfortunately this isn't enough to solve the problem. In most real-life time series, there's overlap between noise and anomalies. In other words, sometimes noise generates data points with larger outlier scores than those associated with smaller anomalies.

[[images/normal-noise-anomaly.png]]

(Adapted from a figure in _Outlier Analysis_ by Charu C. Aggarwal (Springer).)

To address the ["irreducible" component of prediction error](http://scott.fortmann-roe.com/docs/BiasVariance.html), Adaptive Alerting includes the Anomaly Validation module. The idea here is to look for evidence beyond the outlier score that would either confirm or disconfirm a purported anomaly.

The investigatory process takes a little more time to perform, but that's why we split the Anomaly Engine into an Anomaly Detection phase and an Anomaly Validation phase. The Anomaly Detection phase quickly identifies candidate anomalies, but generates more false positives than we'd like to see, due to irreducible error. The Anomaly Validation phase is slower, but we run it only on the small subset of metric points that the Anomaly Detector classifies as anomalies.

We'll begin by looking at the flow, and then we'll look at the underlying module architecture.

# Anomaly Validation flow

[[images/anomaly-validation-flow.png]]

Here's what's happening:

- First, a classified metric point arrives into the Anomaly Validation module from the [Anomaly Detection](Anomaly-Detection) module. The classification is either _normal_, _weak anomaly_ or _strong anomaly_.
- If the metric point is normal, then we end without generating an alert.
- Otherwise, we check to see whether the anomaly has an associated investigation process. An investigation process is just a set of additional queries we can perform to confirm that the anomaly is "real" and not just noise.
- If investigations are defined for the anomaly, then we launch those, and attach any evidence we find to the anomaly.
- Whether or not there was an investigation, now we have to decide whether to generate an alert. If the investigation turned up evidence, or if the anomaly is strong, then we generate an alert. Otherwise, we end without an alert.

That's the process. Now let's look at the underlying architecture.

# Anomaly Validation architecture

[[images/arch-anomaly-validation.png]]

## Pre-filter

## Investigator Selector

## Investigation Launcher

## Investigator Managers

## Investigators

Regarding the corroborating evidence, there are at least a couple of types:

- Ideally, we can find evidence related to the cause of the problem. For example, if the issue is a drop in hotel bookings, then we'd look for evidence that the supporting applications are having problems.
- Additionally, if we see other closely-related metrics behaving in the same way, that would count as evidence even if we're not sure about the cause. Suppose that we see a drop in North American flight bookings. If we see the same thing with respect to European flight bookings, then that would suggest that the drops are real.

## Post-filter
