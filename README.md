# Application Observability and SLOs with Prometheus and Grafana

[![Application Observability and SLOs with Prometheus and Grafana](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

A successful HTTP status can hide wrong order data or an unacceptably slow database call.

## What Was Built

Synthetic client → Nginx and Flask → PostgreSQL → Prometheus and Grafana. The diagram follows the implementation and verification sequence.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| Synthetic client | Check the response contents. |
| Nginx and Flask | Correlate the request and spans. |
| PostgreSQL | Measure the client-side SQL call. |
| Prometheus and Grafana | Summarize correctness and latency. |

## Step by Step

### Step 1 — Prepare the test

Seed a disposable application database with known values. Send periodic requests and compare each response with the expected records.

### Step 2 — Implement the control

Pass the trace identifier through the proxy and application. Compare a slow request with its application and SQL spans.

### Step 3 — Verify the outcome

Choose a measurement window and count every scheduled attempt. Report correctness and latency with their denominators and save the samples.

## Verification Command

Set ORDERS_URL to your test endpoint. Inspect returned values against your seed data; a single request neither checks the full sample nor computes a percentile.

```bash
curl --fail --silent --show-error "$ORDERS_URL"
```

## Proof It Works

In one ten-minute window 599 of 600 attempts returned the expected data. Of those 599 good attempts, 579 completed within 100 ms.

The external probe compared the returned order values, so an HTTP 200 could still count as a bad result. The trace drill and the ten-minute SLO window were separate measurements; avoid combining their timing samples.

## Troubleshooting Lessons

A client SQL span includes network and driver time. A short synthetic test cannot establish a monthly service level.

## Scope and Closeout

The application and monitoring probe used for the AWS exercise are historical. The exact 156 ms client p95 came from a separate workstation sample; the Prometheus window bounded successful p95 at 100 ms or less.

## Scaling and Tradeoffs

Full response checks catch incorrect data that HTTP status misses. Synthetic probes also generate traffic and only measure the journeys represented by their test data.

Add probes by customer journey and region. Keep order IDs out of metric labels, and compare request volume, missing samples and telemetry cost as coverage grows.

## Before Production

Agree on the service objective and measurement window with the service owner. Exercise slow, incorrect and unavailable responses and confirm on-call staff can distinguish them from a broken probe.

## Cost and Cleanup

Stop the probe and restore the earlier monitoring configuration. Preserve aggregate samples separately from logs that may contain request data.
