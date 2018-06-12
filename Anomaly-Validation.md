Anomaly validators aim to limit the number of false positives, which are an Achilles' heel for many monitoring systems. This is a major concern for us since our goal is to scale to millions of metrics.

The idea behind anomaly validators is to do a second pass on classifications that the anomaly detectors generate. This pass is a slower but more careful pass.

Not every metric involves validation. In fact, most don't. The high-level business metrics (e.g., sales funnel) will tend to be the ones that have validation. App metrics might as well. In general, validation involves looking for underlying causes or correlated signals.

Here's roughly the logic involved:

[[images/arch-anomaly-validation.png]]

- The detector will classify most metric points as _normal_. Drop those.
- For _strong anomalies_, we're going to forward those along no matter what. But if validation applies, then gather any available evidence and attach it before sending it off.
- _Weak anomalies_ are the interesting case since we have to distinguish anomalies from noise. If validation isn't required for the metric in question, then drop the metric point. (We may revisit this, but the idea is to avoid noise.)
- Otherwise, gather whatever evidence we can. If we find any, attach it and forward the alert. Otherwise, drop the alert.

Here's the anomaly vs. noise challenge:

[[images/normal-noise-anomaly.png]]

(Adapted from a figure in _Outlier Analysis_ by Charu C. Aggarwal (Springer).)

Regarding the corroborating evidence, there are at least a couple of types:

- Ideally, we can find evidence related to the cause of the problem. For example, if the issue is a drop in hotel bookings, then we'd look for evidence that the supporting applications are having problems.
- Additionally, if we see other closely-related metrics behaving in the same way, that would count as evidence even if we're not sure about the cause. Suppose that we see a drop in North American flight bookings. If we see the same thing with respect to European flight bookings, then that would suggest that the drops are real.
