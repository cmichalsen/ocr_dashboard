# PLAN: OCR Pipeline Dashboard

A Grafana dashboard, in its own folder "OCR Pipeline", that shows how the OCR pipeline on MAIN is
doing: pages per minute, queue depth between the CPU and GPU stages, time per page per engine, pages
rerouted for low confidence, errors, and a PR flow panel (being coded, in review, waiting on Chris).
Chris views it on his phone over Tailscale.

This file is the plan for the whole chain. Each PR gets a detailed section (with milestones for the
coder) when it starts. PR 1 is merged; PR 2 is detailed below.

## Shared contract

### Where things run

| Thing | Where | Address |
|---|---|---|
| OCR pipeline (Rust blocks) | MAIN | 10.0.0.82, metrics on port 9470 when `--metrics-port 9470` is set |
| pr-status tool (Rust) | MAIN | 10.0.0.82, metrics on port 9471 |
| Prometheus | NAS, Dockge stack `lab` | 10.0.0.41:9090, data source uid `prom` |
| Grafana | NAS, Dockge stack `lab` | 10.0.0.41:3000 |

### Repos

- Dashboard repo (name to be confirmed by Chris): docs, `dashboards/ocr-pipeline.json`, the
  Prometheus scrape snippet, and the `pr-status` tool in `pr-status/`. PRs 1 to 3, 7 and 8 to 12.
- `cmichalsen/ocr_scanning`: the pipeline itself. PRs 4 to 6 add the metrics endpoint there.

### Metrics (the contract every PR follows)

| Name | Type | Labels | Fed by | Shown in |
|---|---|---|---|---|
| `ocr_pages_processed_total` | counter | `block`, `engine` | every block, PR 5 | Pages per minute (PR 2) |
| `ocr_page_seconds` | histogram | `engine` | block 5 | Time per page (later PR) |
| `ocr_queue_depth` | gauge | none | block 6 | Queue depth (later PR) |
| `ocr_pages_rerouted_total` | counter | none | block 6 | Rerouted pages (later PR) |
| `ocr_errors_total` | counter | `block`, `kind` | every block, PR 6 | Errors (PR 7) |
| `ocr_prs` | gauge | `state` = `coding`, `in_review`, `waiting_on_chris` | pr-status, PRs 8 to 10 | PR flow (PR 11) |

- Label values are short fixed words only (for example `triage`, `cpu`, `gpu`, `open_failed`).
  Never file names, paths, document ids or document text.
- The exact `block`, `engine` and `kind` word lists are fixed in the PR that first uses them.

### Dashboard rules

- One new dashboard, uid `ocr-pipeline`, title "OCR Pipeline", in a new folder "OCR Pipeline".
- Data source uid `prom`. Default time range: last 1 hour, refresh every 10 seconds.
- Never edit, export over or delete existing dashboards (Lab TV, pipeline-test), data sources or
  Prometheus jobs. Chris imports the dashboard and adds the scrape job himself, following the README.
- Panels should read well on a phone: one column, big numbers, short titles.

### Safety rules (also printed in the README)

- Grafana stays on the LAN and Tailscale only: no router port forwarding, no Tailscale Funnel, and
  the Grafana login stays on.
- The metrics ports on MAIN are opened in the Windows firewall to the NAS (10.0.0.41) only.
- The repo is public: no work data, company files, secrets, tokens or passwords. `.env` files are
  ignored by git.
- `pr-status` uses the gh CLI's existing sign-in on MAIN and never reads, prints or stores a token.

### Size and review rules

- One panel, one function or one short config file per PR. Under about 100 changed lines, not
  counting the dashboard JSON's boilerplate.
- Only one PR waits on Chris at a time. The next PR starts only after he merges the last one.
- Qwen writes every product file. Claude plans and opens the PR. A different model reviews (Gemini
  through agy when it has quota, otherwise Claude), at most 3 rounds. The PR opens only when the
  latest review has no blocker or major findings; otherwise an issue with the open findings is
  opened and assigned to Chris.
- PR descriptions have: what this adds; how it works in everyday words; new ideas in this PR, each
  with a one-line explanation; how to see it; tests and results; review rounds; size.

## The chain

| PR | Repo | Branch | Adds |
|---|---|---|---|
| 1 | dashboard | `dash/01-metrics-doc` | `METRICS.md`, `README.md` skeleton, `.gitignore` (no code) |
| 2 | dashboard | `dash/02-pages-panel` | `dashboards/ocr-pipeline.json` with one panel, pages per minute; README import steps |
| 3 | dashboard | `dash/03-scrape-job` | `prometheus/ocr-pipeline-job.yml` (job `ocr-pipeline`, target 10.0.0.82:9470, 5 s interval); README steps for the NAS and the MAIN firewall rule |
| 4 | ocr_scanning | `metrics/04-endpoint` | `/metrics` endpoint, served only when `--metrics-port` is set |
| 5 | ocr_scanning | `metrics/05-count-pages` | increment `ocr_pages_processed_total` per page |
| 6 | ocr_scanning | `metrics/06-count-errors` | increment `ocr_errors_total` per error |
| 7 | dashboard | `dash/07-errors-panel` | Errors panel |
| 8 | dashboard | `dash/08-pr-status-file` | `pr-status`: read the loop's status file (coding / in review) |
| 9 | dashboard | `dash/09-pr-status-gh` | `pr-status`: count open PRs waiting on Chris's review with the gh CLI |
| 10 | dashboard | `dash/10-pr-status-serve` | `pr-status`: serve `ocr_prs` on `/metrics` (port 9471); scrape job snippet |
| 11 | dashboard | `dash/11-pr-flow-panel` | PR flow panel |
| 12 | dashboard | `dash/12-phone` | README steps to open the dashboard on the phone over Tailscale |
| later | dashboard | | Time per page panel (with block 5); queue depth and rerouted panels (with block 6) |

Notes for later PRs:

- PR 2 query: `sum by (engine) (rate(ocr_pages_processed_total[1m])) * 60`. Until PR 5 lands the
  panel shows "No data", and the README says so.
- PR 4 picks a small Prometheus client crate (decided when PR 4 is planned; it must not need a
  token or a network call besides serving the port). The port is off unless the flag is given.
- PR 8: the loop harness (outside the repo) writes a small status file; its format is fixed in PR 8.
- PR 9 runs `gh pr list --search "review-requested:cmichalsen" --state open --json number`.
  It counts PRs only; titles and bodies are never exported.

## PR 1: METRICS.md, README.md skeleton, .gitignore

Branch: `dash/01-metrics-doc`. No code. Three files, all new:

- `METRICS.md`
- `README.md`
- `.gitignore`

Plain words throughout: short sentences, no jargon without a one-line explanation. Target: under
about 100 changed lines in total.

### Milestone 1: METRICS.md

File: `METRICS.md`.

1. Title `# Metrics`, then one or two sentences: what a metric is (a named number the pipeline
   reports, which Prometheus reads every few seconds and Grafana draws).
2. Section `## Metric types` with exactly three bullets, one line each:
   - counter: a number that only goes up, like a car's odometer; Grafana shows how fast it grows.
   - gauge: a number that goes up and down, like a speedometer; Grafana shows its current value.
   - histogram: counts how many things fell into each size bucket (for example pages that took under
     1 second, under 5 seconds); used to show typical and slow times.
3. Section `## Labels`: one or two sentences: a label is a short tag on a metric that lets a panel
   split it (for example by engine). Then the rule: label values are short fixed words only, never
   file names, paths or document text.
4. Section `## The metrics`: one `###` subsection per metric, in the table order of the Shared
   contract, each with these five bullets, in this order:
   - What it counts: one plain sentence.
   - Type: counter / gauge / histogram.
   - Labels: names and what they mean, or "none".
   - Fed by: which block (or tool), and "coming in PR n" where the plan says so.
   - Shown in: which panel, and "coming in PR n" (or "coming in a later PR").
   For `ocr_prs`, list the three `state` values and say what each one means in one short phrase.

### Milestone 2: README.md skeleton

File: `README.md`.

1. Title `# OCR Pipeline Dashboard`.
2. These sections, in this order, each `##`:
   - What it does: two or three sentences (a Grafana dashboard for the OCR pipeline on MAIN; list
     the six panels in one sentence; viewed on the phone over Tailscale).
   - What you need: bullets: Prometheus and Grafana on the NAS (lab stack), the OCR pipeline on MAIN,
     a Grafana login, Tailscale on the phone for remote viewing.
   - How to import the dashboard: one line "Coming in PR 2."
   - How to check the numbers: one line pointing to `METRICS.md`, then "Step-by-step checks
     coming in PR 3 (Prometheus) and PR 4 (the pipeline's metrics page)."
   - Where things run: the "Where things run" table from the Shared contract, with "(coming in
     PR 4)" after port 9470 and "(coming in PR 10)" after port 9471.
   - Safety rules: the four bullets from the Shared contract's safety rules, in plain words.
3. No other sections. No install steps yet.

### Milestone 3: .gitignore

File: `.gitignore`, with a comment line and two patterns:

```
# Never commit secrets: .env files hold passwords and tokens
.env
.env.*
```

### Checks (run by the harness before review)

- The three files exist and nothing else changed.
- Every metric name in METRICS.md matches the Shared contract table exactly.
- No IP address in any file except 10.0.0.82 and 10.0.0.41; no token-like strings; no file names
  of real documents.
- `git check-ignore .env` and `git check-ignore .env.local` both succeed.
- Total changed lines under about 100 (`git diff --stat`).

## PR 2: pages per minute panel and import steps

Branch: `dash/02-pages-panel`. Files:

- `dashboards/ocr-pipeline.json` (new): the dashboard with one panel.
- `README.md`: the "How to import the dashboard" section gets real steps.
- `QWEN.md` (new): the coder's rules, written by Claude from PR 1's review notes (Chris's rule: lessons
  from each merged PR ride in the next PR). Not written by the coder.

Target: under about 100 changed lines, not counting the JSON's boilerplate.

### Milestone 1: dashboards/ocr-pipeline.json

A Grafana 12 dashboard JSON (the kind you get from "Export, Export as JSON") with exactly these values
and nothing else that is not needed:

- Top level: `"uid": "ocr-pipeline"`, `"title": "OCR Pipeline"`, `"tags": ["ocr"]`,
  `"schemaVersion": 41`, `"editable": true`, `"refresh": "10s"`,
  `"time": {"from": "now-1h", "to": "now"}`, `"timezone": "browser"`, `"version": 1`,
  `"panels"` with exactly one panel. No `"id"` field (Grafana gives one on import).
- The panel: `"id": 1`, `"type": "timeseries"`, `"title": "Pages per minute"`,
  `"description": "Pages finished per minute, one line per engine. Shows No data until the pipeline reports pages."`,
  `"gridPos": {"h": 8, "w": 24, "x": 0, "y": 0}` (full width, which reads well on a phone),
  `"datasource": {"type": "prometheus", "uid": "prom"}`.
- One query (target): `"refId": "A"`, same datasource object,
  `"expr": "sum by (engine) (rate(ocr_pages_processed_total[1m])) * 60"`,
  `"legendFormat": "{{engine}}"`.
- `"fieldConfig": {"defaults": {"unit": "short", "min": 0, "decimals": 1,
  "custom": {"lineWidth": 2, "fillOpacity": 10}}, "overrides": []}`.
- `"options": {"legend": {"displayMode": "list", "placement": "bottom", "showLegend": true},
  "tooltip": {"mode": "multi", "sort": "desc"}}`.
- Two-space indentation, keys in the order listed.

### Milestone 2: README import steps

Replace the line "Coming in PR 2." under "How to import the dashboard" with numbered steps in plain
words (about 10 lines):

1. Open Grafana at http://10.0.0.41:3000 and sign in.
2. Make the folder once: Dashboards, New, New folder, name it `OCR Pipeline`.
3. Import: Dashboards, New, Import, then upload `dashboards/ocr-pipeline.json` (or paste its text).
4. Pick the folder `OCR Pipeline` and click Import. If Grafana shows "Import (Overwrite)" instead,
   stop: another dashboard already uses the uid (a fixed id Grafana uses to tell dashboards apart)
   `ocr-pipeline`.
5. The panel says "No data" until the pipeline reports pages (PRs 4 and 5) and Prometheus reads them
   (PR 3). That is expected.
6. To update it after a later PR: import the new file the same way and click "Import (Overwrite)";
   it only replaces the dashboard with uid `ocr-pipeline`.

Also update the first sentence of "What it does": the dashboard now exists ("This repo holds a
Grafana dashboard ... (one panel so far)").

Then one sentence, "What the panel shows", explaining the query in plain words: `rate(...[1m])` is how
fast the page counter grew per second over the last minute, `* 60` turns that into pages per minute,
and `sum by (engine)` gives one line per engine.

### Checks (run by the harness before review)

- Only `dashboards/ocr-pipeline.json`, `README.md`, `QWEN.md` and `PLAN.md` changed.
- The JSON parses; uid `ocr-pipeline`; exactly one panel; datasource uid `prom`; the expr is exactly the
  one above.
- Prometheus on the NAS accepts the query (`/api/v1/query` returns status success; an empty result is
  fine before PR 5).
- No IP addresses except 10.0.0.82 and 10.0.0.41; nothing token-like.
- Changed lines outside the JSON under about 100.
