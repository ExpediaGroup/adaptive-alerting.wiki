This page describes the Adaptive Alerting architecture. We'll start at the highest level and dig deeper as we progress.

# The high-level view

[[images/arch-high-level.png]]

At the highest level, Adaptive Alerting comprises three key concerns:

- An **Anomaly Detection** runtime that accepts incoming metric streams from arbitrary source systems and classifies individual metric points as _normal_, _weak anomalies_ or _strong anomalies_;
- a **Model Building** system that trains (some of) the models underlying the anomaly detectors; and
- a **Model Selection and Autotuning** system that automatically picks the best model and tuning for a given metric.

Consumers for Anomaly Detection classifications include both users (development and operational staff) and automated response systems.

Let's take a look at the next level down.

## The mid-level view

[[images/arch-mid-level.png]]
