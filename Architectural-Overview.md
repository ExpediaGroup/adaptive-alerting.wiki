This page describes the Adaptive Alerting (AA) architecture. We'll start at the highest level and dig deeper as we progress.

# Our goals

We're creating AA with several goals in mind:

- The overarching goal is to **reduce _mean time to detect_ (MTTD)** production incidents. This is the average time between the onset of some production incident and somebody's knowing about it, which could be a person or else an automated response system. There are different ways of thinking about what it means to "know about" an incident, but for us it doesn't count if there's an alert that gets lost in a flood of alerts, even if there's some sense in which the monitoring system "knew about" the incident. (AA can monitor things besides production incidents too. For example it can monitor signals that predict production incidents. But fundamentally we're trying to keep the site up.)
- To support this, we need to be **monitor as many signals of health as possible**. Otherwise we miss problems, and MTTD suffers. The signals or metrics in question can represent business-, application- or system-level concerns. Our working assumption is that in a large business there are many thousands if not millions of such concerns, and so **AA needs to scale accordingly**.
- For scalability, we must **aggressively limit the number of false positives (i.e., spurious alerts)**.
- Also for scalability, we must **automate model selection and tuning**. Typical users won't know the difference between (say) an EWMA-based anomaly detector and an LSTM-based anomaly detector, much less how to tune them. Multiply that by thousands or millions of metrics and it's clear that we have to automate this.

With those goals in place, we can look at the system architecture.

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

The diagram above offers additional detail. Let's look at the different systems in turn.

**Anomaly Detection.** As we noted above, the Anomaly Detection system's job is to process incoming metric streams, decide which points represent anomalies and pass that information on to downstream systems (end user alerting and automated response). But now we can see some key pieces:

- A **model router**, which determines for any given metric point which anomaly detector to send it to. Basically we look at which metric the point comes from, and then look up a metric-to-model mapping that lives in the Model Service. More on this below.
- A set of **anomaly detectors**, whose job is to decide _quickly_ for a given point whether it looks like an anomaly. Anomaly detectors generally do this by comparing the observed time series value to a prediction produced by some underlying time series model. If the observation is "too far" away from the prediction, the anomaly detector classifies the point either as a weak anomaly (the point is too far from the prediction, but not by much) or else a strong anomaly (the point is quite far away from what the model predicted).
- A set of **anomaly validators**. Anybody familiar with monitoring systems knows that one big problem is false alerts--alerts that occur even though nothing is actually wrong. False positives are bad because they draw attention away from the alerts that are "real", and ultimately undermine the users' confidence in the system. In order to scale AA out to handling millions of metrics, we need to place strong bounds on the number of false positives, and that's where anomaly validation comes in. Here we perform a more detailed inspection of candidate anomalies before passing them on as such to downstream systems.

**Model Building.** Not all time series models involve offline training, but many of the interesting ones do. Model building encompasses both the scheduling of training jobs as well as the training itself.

In the diagram you can see that we have a repository for training data as well as a model repository. Both of these are based on Amazon S3, at least for now. The idea is that Model Building consumes training data and produces models, which are in turn loaded into the Anomaly Detection system for (you guessed it) anomaly detection. Training data arrives by way of a pipe connecting the incoming metric topic to the training data repo.
