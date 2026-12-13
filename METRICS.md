# Metrics

A metric is a named number that the pipeline reports. Prometheus reads it every few seconds and Grafana draws it on a dashboard.

## Metric types

- counter: a number that only goes up, like a car's odometer; Grafana shows how fast it grows.
- gauge: a number that goes up and down, like a speedometer; Grafana shows its current value.
- histogram: counts how many things fell into each size bucket (for example pages that took under 1 second, under 5 seconds); used to show typical and slow times.

## Labels

A label is a short tag on a metric that lets a panel split it, for example by engine. Label values are short fixed words only. Never file names, paths or document text.

## The metrics

### `ocr_pages_processed_total`

- What it counts: the number of pages the pipeline has finished processing.
- Type: counter.
- Labels: `block` (which stage of the pipeline), `engine` (which OCR engine; word list fixed in PR 5).
- Fed by: every block; coming in PR 5.
- Shown in: Pages per minute panel; coming in PR 2.

### `ocr_page_seconds`

- What it counts: how long each page took to process, grouped into time buckets.
- Type: histogram.
- Labels: `engine` (which OCR engine).
- Fed by: block 5; coming in a later PR.
- Shown in: Time per page panel; coming in a later PR.

### `ocr_queue_depth`

- What it counts: how many pages are waiting between the CPU stage and the GPU stage right now.
- Type: gauge.
- Labels: none.
- Fed by: block 6; coming in a later PR.
- Shown in: Queue depth panel; coming in a later PR.

### `ocr_pages_rerouted_total`

- What it counts: the number of pages sent to another engine because the first result had low confidence.
- Type: counter.
- Labels: none.
- Fed by: block 6; coming in a later PR.
- Shown in: Rerouted pages panel; coming in a later PR.

### `ocr_errors_total`

- What it counts: the number of errors the pipeline has hit.
- Type: counter.
- Labels: `block` (which stage), `kind` (what type of error, for example `open_failed`; word list fixed in PR 6).
- Fed by: every block; coming in PR 6.
- Shown in: Errors panel; coming in PR 7.

### `ocr_prs`

- What it counts: how many pull requests are in each step right now.
- Type: gauge.
- Labels: `state`: `coding` (being written by the coder model), `in_review` (being checked by the reviewer model), `waiting_on_chris` (waiting on Chris's review).
- Fed by: the `pr-status` tool; coming in PRs 8 to 10.
- Shown in: PR flow panel; coming in PR 11.
