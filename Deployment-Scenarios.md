There are a number of different ways you can deploy Adaptive Alerting (AA) into your operational environment. Here we describe some of them. Because AA focuses entirely on the problem of classifying streaming metric data as either normal or anomalous, you have a great deal of deployment flexibility.

## Scenario 1: The minimalist

[[images/deploy/aa-deploy-1.png]]

This is the most minimal way to deploy AA. It may be a bit _too_ minimal as you won't be able to see much without dashboards, but at least you can get alerts.

## Scenario 2: Basic monitoring

[[images/deploy/aa-deploy-2.png]]

In this deployment scenario we add a metric store and dashboards to allow you to see the metrics you're monitoring. At Expedia we use [Metrictank](https://github.com/grafana/metrictank) as a metric store and [Grafana](https://github.com/grafana/grafana) dashboards. But it's up to you.

## Scenario 3: Diagnostics via central logging and telemetry

[[images/deploy/aa-deploy-3.png]]

After you have basic monitoring in place, you will generally want to be able to diagnose operational issues that arise. Central logging and app telemetry are a huge help. You can use something like [Splunk](https://www.splunk.com/) or the [ELK stack](https://www.elastic.co/elk-stack) for central logging.

For app telemetry, naturally we recommend giving [Haystack](https://expediadotcom.github.io/haystack/) a try.

You can feed logging data and telemetry data into the metric streams for AA-based monitoring.

## Scenario 4: Toward no-ops

[[images/deploy/aa-deploy-4.png]]

This is the ambitious scenario where you're trying to automate as much as you can. Here you can feed AA anomaly classifications into an automated response system, which runs through automated diagnostic and action playbooks. Sometimes the automated response system will need to let people know what's going on, or else ask them for assistance, and that's what the link from the action playbooks to alert management is doing.
