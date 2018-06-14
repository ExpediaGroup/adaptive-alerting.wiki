- [Our goals](#our-goals)
- [The high-level view](#the-high-level-view)
- [The mid-level view](#the-mid-level-view)
  - [Anomaly Detection](#anomaly-detection)
  - [Model Building](#model-building)
  - [Model Selection and Autotuning (MSA)](#model-selection-and-autotuning-msa)
  - [Model Service](#model-service)
- [Code modules](#code-modules)
  - [`core`](#core-module)
  - [`modelservice`](#modelservice-module)
  - [`modeltrain`](#modeltrain-module)
  - [`msa`](#msa-module)
  - [`anomdetect`](#anomdetect-module)
  - [`anomvalidate`](#anomvalidate-module)
  - [`kafka`](#kafka-module)
  - [`tools`](#tools-module)
  - [`samples`](#samples-module)

This page describes the Adaptive Alerting (AA) architecture. We'll start at the highest level and dig deeper as we progress.

# Our goals

We're creating AA with several goals in mind:

- The overarching goal is to **reduce _mean time to detect_ (MTTD)** production incidents. This is the average time between the onset of some production incident and somebody's knowing about it, where "somebody" could be a person or else an automated response system. There are different ways of thinking about what it means to "know about" an incident, but for us it doesn't count if there's an alert that gets lost in a flood of alerts, even if there's some sense in which the monitoring system "knew about" the incident. (AA can monitor things besides production incidents too. For example it can monitor signals that predict production incidents. But fundamentally we're trying to keep the site up.)
- To support this, we need to **monitor as many signals of health as possible**. Otherwise we miss problems, and MTTD suffers. The signals or metrics in question can represent business-, application- or system-level concerns. Our working assumption is that in a large business there are many thousands if not millions of such concerns, and so **AA needs to scale accordingly**.
- For scalability, we must **aggressively limit the number of false positives (i.e., spurious alerts)**. These draw attention away from the true positives and undermine the effectiveness of the monitoring system.
- Also for scalability, we must **automate model selection and tuning**. Typical users won't know the difference between (say) an EWMA-based anomaly detector and an LSTM-based anomaly detector, much less how to tune them. Multiply that by thousands or millions of metrics and it's clear that we have to automate this.

With those goals in place, we can look at the system architecture.

# The high-level view

[[images/arch-high-level.png]]

At the highest level, Adaptive Alerting comprises three key concerns:

- An **Anomaly Engine**, which the runtime that accepts incoming metric streams from arbitrary time series **metric source systems**; classifies individual metric points as _normal_, _weak anomalies_ or _strong anomalies_; and then passes them along to consumer systems such as **alert management systems** (for end users) and **automated response systems** (automated workflows to remediate problems);
- a **Model Building** system that trains (some of) the models underlying the anomaly detectors; and
- a **Model Selection and Autotuning** system that automatically picks the best model and tuning for a given metric.

Let's take a look at the next level down.

# The mid-level view

[[images/arch-mid-level.png]]

The diagram above offers additional detail. Let's look at the different systems in turn.

## Anomaly Detection

As we noted above, the Anomaly Detection system's job is to process incoming metric streams, decide which points represent anomalies and pass that information on to downstream systems (end user alerting and automated response). But now we can see some key pieces:

- A **metric router** (not shown, but part of Anomaly Detection), which determines for any given metric point which anomaly detector to send it to. Basically we look at which metric the point comes from, and then look up a metric-to-model mapping that lives in the Model Service. See [Anomaly Detection](Anomaly-Detection) for more details.
- A set of **anomaly detectors**, whose job is to decide _quickly_ for a given point whether it looks like an anomaly. Anomaly detectors generally do this by comparing the observed time series value to a prediction produced by some underlying time series model. If the observation is "too far" away from the prediction, the anomaly detector classifies the point either as a weak anomaly (the point is somewhat far from the prediction, and warrants further investigation) or else a strong anomaly (the point is quite far away from what the model predicted). See [Anomaly Detection](Anomaly-Detection) for more details.
- A set of **anomaly validators**. Anybody familiar with monitoring systems knows that one big problem is false alerts--alerts that occur even though nothing is actually wrong. False positives are bad because they draw attention away from the alerts that are "real", and ultimately undermine the users' confidence in the system. In order to scale AA out to handling millions of metrics, we need to place strong bounds on the number of false positives, and that's where anomaly validation comes in. Here we perform a more detailed inspection of candidate anomalies before passing them on as such to downstream systems. See [Anomaly Validation](Anomaly-Validation) for more information.

## Model Building

Not all time series models involve offline training, but many of the interesting ones do. Model building encompasses both the scheduling of training jobs as well as the training itself.

Training jobs come into model building through a topic. They come from three sources:

- Model Selection and Autotuning jobs that run as part of the model search process;
- scheduled rebuilds that typically occur on a regular period; and
- "performance rebuilds" that occur when the Performance Monitor detects that a model fit has degraded.

In the diagram you can see that we have a repository for training data as well as a model repository. Both of these are based on Amazon S3, at least for now. The idea is that Model Building consumes training data and produces models, which are in turn loaded into the Anomaly Detection system for (you guessed it) anomaly detection. Training data arrives by way of a pipe connecting the incoming metric topic to the training data repo.

## Model Selection and Autotuning (MSA)

Earlier we noted the need to perform automated model selection and autotuning on behalf of users. The "autotuning" piece is more commonly known as "hyperparameter optimization" (HPO) in machine learning circles. Here's what these mean in quasi-layperson's terms:

- **Model selection** is determining which _family_ of model best applies to a given time series. There are many different model families, and they serve different purposes. For example, we might choose to use a constant threshold model for a metric that tracks the amount of disk available, or for a metric that represents the success rate for some given transaction. On the other hand, for a metric with strong daily and weekly seasonalities, we'd probably want to use something like [Twitter's Seasonal Hybrid ESD](https://github.com/twitter/AnomalyDetection), [random cut forests](https://aws.amazon.com/blogs/machine-learning/use-the-built-in-amazon-sagemaker-random-cut-forest-algorithm-for-anomaly-detection/) or perhaps an [LSTM network](http://colah.github.io/posts/2015-08-Understanding-LSTMs/). The challenging task for model selection is to find the right model family.
- **Hyperparameter optimization (HPO).** To generate models from a given family, we run machine learning training algorithms. These training algorithms use training data to "fit" a model to the data, which means to find the parameter values for that model that produce the best performance on real-world (non-training) data. It turns out that the algorithms themselves have parameters that need to be chosen. These algorithm parameters (as opposed to the model parameters) are called _hyperparameters_. It's often a challenging hit-or-miss process to find the right hyperparameters for a given model. The HPO problem is to automate the search for good hyperparameters.

Once MSA finds the right model and hyperparameters, it saves this information in the Model Service (see below). This informs the Model Build process.

## Model Service

The Model Service plays a supporting role. It provides data services to the other AA subsystems. For example, MSA needs a place to save the metric-to-model mappings it discovers, and the metric router needs a place to look those up. Model Building needs to know which models are due for rebuilds. Anomaly Detection needs to store user preferences around threshold sensitivity. The Model Service provides a shared location within the architecture to manage this sort of data.

# Code modules

The codebase is organized into a number of Maven modules:

[[images/code-modules.png]]

Modules higher up in the diagram depend on modules lower in the diagram. For example, the Samples module depends on everything, and everything depends on the Core module.

Here are brief descriptions of the modules. Each module has a wiki page with more details.

## `core` module

The `core` module contains code that many or even all other modules want to use. This is generally utility code, though domain code makes sense in certain cases too. For example, model evaluation is a common concern across multiple modules (we use it for model selection and autotuning, training, and model performance monitoring), so the `core` contains model evaluation components.

## `modelservice` module

The `modelservice` module contains the Model Service as described above.

## `modeltrain` module

Certain anomaly detection models require offline training. `modeltrain` provides an interface for attaching model training algorithms to the system so that they can be invoked during model selection and autotuning, or just as part of the periodic retraining that models undergo.

We expect that this will mostly be a thin interface into external training algos, such as one might find in a machine learning framework like Tensorflow. The idea is to deploy those models into an AA environment as Docker containers, and have the `modeltrain` interface know how to invoke those.

## `msa` module

The `msa` module handles Model Search and Autotuning, as described above.

## `anomdetect` module

The `anomdetect` contains anomaly detectors as well as the model performance monitor. See [Anomaly Detection](Anomaly-Detection) for more details.

## `anomvalidate` module

The `anomvalidate` module contains anomaly validators. See [Anomaly Validation](Anomaly-Validation) for more details.

## `kafka` module

The `kakfa` module adapts other modules for use in a Kafka environment. Specifically we use it for the Anomaly Detection modules, `anomdetect` and `anomvalidate`.

## `tools` module

The `tools` module contains model development tools, such as data sources and visualization tools. See [Tools](Tools) for more details.

## `samples` module

The `samples` module contains sample data pipelines that we build using the `tools` module. See [Samples](Samples) for more details.
