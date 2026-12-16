# Application Observability and SLOs with Prometheus and Grafana

[![Application Observability and SLOs with Prometheus and Grafana](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

A successful HTTP status can hide wrong order data or an unacceptably slow database call.

## What Was Built

The synthetic probe called the application through the load balancer and checked the returned records. Prometheus scraped the probe’s metrics, and Grafana displayed request correctness and latency over the measurement window.

In a separate drill on the sandbox API host, **OpenTelemetry (OTel)** showed what happened inside a single request. Flask and the PostgreSQL driver (psycopg2) emitted spans over OTLP/HTTP to a temporary **OpenTelemetry Collector**. The Collector forwarded traces to **Grafana Tempo**. Its filelog receiver read application events from a dedicated JSON log and forwarded them to **Grafana Loki**. Each event carried the request’s trace ID so the operator could find the matching log and trace.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| Synthetic client | Check the response contents. |
| Nginx, Flask and PostgreSQL | Serve the request through the web, API and database tiers. |
| Prometheus and Grafana | Collect probe metrics and display correctness and latency over time. |
| OpenTelemetry instrumentation | Record the Flask request span and the driver’s SQL spans. |
| OpenTelemetry Collector | Receive spans over OTLP/HTTP, read the application log with filelog, and route each signal to its backend. |
| Grafana Tempo | Retrieve the request trace and inspect its spans. |
| Grafana Loki | Find the application event with the same trace ID and inspect the recorded outcome. |

## Step by Step

### Step 1 — Prepare the test

Seed a disposable application database with known values. Send periodic requests and compare each response with the expected records.

### Step 2 — Implement the control

For the tracing drill, instrument the test API and database driver, and include the current trace ID in each application event. Configure the Collector’s trace pipeline for Tempo and its log pipeline for Loki.

### Step 3 — Verify the outcome

Retrieve one request trace from Tempo and find the event with the same trace ID in Loki. For the separate SLO measurement, count every scheduled attempt and report how many returned the expected data within the latency target.

## Verification Command

Set ORDERS_URL to your test endpoint. Inspect returned values against your seed data; a single request neither checks the full sample nor computes a percentile.

```bash
curl --fail --silent --show-error "$ORDERS_URL"
```

## Proof It Works

In one ten-minute window 599 of 600 attempts returned the expected data. Of those 599 good attempts, 579 completed within 100 ms.

The external probe compared returned values with the fixture, so a response with HTTP 200 could still count as incorrect.

**Collector drill.** A healthy request returned HTTP 200, with a Flask server span, a SQL client span and a matching log entry. Pointing the test worker at a closed database port produced HTTP 503. Tempo showed the error on the server span and Loki identified PostgreSQL in the corresponding event. The connection failed before a query ran. Restoring the database settings on the same test port brought back HTTP 200 and a SQL span. The verifier matched trace IDs across both backends before the temporary services were stopped.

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
