---
title: "Introducing KubeRush — rush telemetry out of Kubernetes"
date: 2026-12-03T18:00:00-05:00
description: "A Go-based Kubernetes telemetry utility aimed at shipping logs, metrics, and traces with a simple operational model"
featured: true
draft: false
toc: true
categories:
  - Kubernetes
tags:
  - golang
  - kubernetes
  - observability
  - telemetry
  - tools
---

When you're running workloads on Kubernetes, getting telemetry out of the cluster is usually not the hard part — operating the whole collection pipeline is. Between agents, configs, exporters, and the usual glue, things can get noisy fast. I wanted something simpler: a single utility that could discover workloads across the cluster and rush logs, metrics, and traces to the observability platforms I care about.

That's the idea behind [KubeRush](https://github.com/rahulkj/kuberush).

KubeRush (`kuberush`) is a Go-based, high-performance Kubernetes telemetry utility that aims to discover workloads across **all namespaces** and ship **logs, metrics, and traces** to common observability platforms. The tagline I've been using for it sums it up pretty well: *“Rush telemetry out of Kubernetes—fast, unified, boring to operate.”*

> KubeRush is in an early design/scaffolding phase right now, so APIs, config, and exporters are still subject to change.

---

## What KubeRush is aiming to do

The goal is to keep the operational model simple while covering the core telemetry signals you need from a Kubernetes cluster.

At a high level, KubeRush is being designed around:

- **Cluster-wide discovery** — pod and container discovery through the Kubernetes API using informers, across all namespaces, with filters.
- **Logs** — stream container logs via the Kubernetes API with Kubernetes metadata enrichment.
- **Metrics** — annotation-driven Prometheus endpoint scraping with enrichment, plus OTLP metrics ingestion/export support (including conversion of scraped Prometheus metrics to OTLP).
- **Traces** — an OTLP/HTTP receiver with Kubernetes metadata enrichment and OTLP trace export/forwarding.
- **Exporters** — a broad set of sinks/exporters for common observability platforms.
- **Ops basics** — a single static Go binary, health endpoint, Prometheus-format self-metrics, namespace/label filtering, sharding, and deployment manifests.

---

## Logs, metrics, and traces

The plan is to treat all three telemetry signals as first-class citizens.

For **logs**, KubeRush streams container logs using the Kubernetes API follow mechanism and enriches them with Kubernetes metadata. That makes it easier to ship useful context downstream without bolting on extra processing later.

For **metrics**, the approach is annotation-driven Prometheus scraping with enrichment. There's also OTLP metrics ingestion/export support in the plan, including converting scraped Prometheus metrics into OTLP.

For **traces**, the roadmap includes an OTLP/HTTP receiver that enriches trace data with Kubernetes metadata (pod, node, labels through informer lookups) and forwards it through an OTLP trace export pipeline.

---

## Exporters and pipeline controls

One of the things I want KubeRush to get right is flexibility on the output side. The target exporter set includes:

- stdout
- OTLP (logs/metrics/traces)
- Loki
- Splunk HEC
- Elasticsearch
- Prometheus Remote Write
- Datadog Logs
- CloudWatch Logs
- GCP Cloud Logging
- Azure Monitor Logs
- New Relic (OTLP convenience)

Alongside that, the design includes buffered batching/retries, optional disk spool/DLQ, compression, and configurable pipeline controls. Those are the kinds of operational details that matter once you're past the "hello world" stage.

---

## Operational model

The operational side is intentionally boring — in a good way.

The target shape is a single static Go binary with:

- a health endpoint
- Prometheus-format KubeRush self-metrics at `/metrics`
- namespace and label filtering
- sharding
- CLI/config feature flags
- Helm/Kustomize manifests
- RBAC examples

The quickstart direction is simple:

```bash
go build ./cmd/kuberush
kuberush --config ./config.yaml
```

Of course, the real install path will need the right kubeconfig/RBAC permissions for pod list/watch and log access, but the intent is to keep setup and day-2 operations straightforward.

---

## Where things stand

KubeRush is still early. The repo currently has the initial architecture ADR, plan, install/examples docs, delivery semantics notes, and a benchmarks template. The implementation is evolving, and the interfaces will likely move around as the design gets exercised.

That's also why I'm treating this as an intro to the direction, not a "it's done" announcement. The interesting part right now is the shape of the tool: one Go binary, all namespaces, logs/metrics/traces, and a practical set of exporters.

If that sounds useful, keep an eye on [KubeRush](https://github.com/rahulkj/kuberush) as it takes shape.

Enjoy!