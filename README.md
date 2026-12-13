# OCR Pipeline Dashboard

## What it does

This repo holds a Grafana dashboard for the OCR pipeline running on MAIN (one panel so far).
When finished it will have six panels: pages per minute, time per page, queue depth, rerouted pages,
errors, and PR flow. You can view it on your phone over Tailscale.

## What you need

- Prometheus and Grafana running on the NAS (Dockge stack `lab`).
- The OCR pipeline running on MAIN.
- A Grafana login.
- Tailscale installed on your phone for remote viewing.

## How to import the dashboard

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

What the panel shows: the panel's query is
`sum by (engine) (rate(ocr_pages_processed_total[1m])) * 60`.
`rate(...[1m])` is how fast the page counter grew per second over the last minute.
`* 60` turns that into pages per minute.
`sum by (engine)` gives one line per engine.

## How to check the numbers

See `METRICS.md` for what each metric means. Step-by-step checks coming in PR 3 (Prometheus) and PR 4 (the pipeline's metrics page).

## Where things run

| Thing | Where | Address |
|---|---|---|
| OCR pipeline (Rust blocks) | MAIN | 10.0.0.82, metrics on port 9470 when `--metrics-port 9470` is set (coming in PR 4) |
| pr-status tool (Rust) | MAIN | 10.0.0.82, metrics on port 9471 (coming in PR 10) |
| Prometheus | NAS, Dockge stack `lab` | 10.0.0.41:9090, data source uid `prom` |
| Grafana | NAS, Dockge stack `lab` | 10.0.0.41:3000 |

## Safety rules

- Grafana stays on the LAN and Tailscale only. No router port forwarding (opening a port on the home router to the internet), no Tailscale Funnel (a Tailscale feature that puts a device on the public internet), and the Grafana login stays on.
- The metrics ports on MAIN are opened in the Windows firewall to the NAS (10.0.0.41) only.
- The repo is public: no work data, company files, secrets, tokens or passwords. `.env` files are ignored by git.
- `pr-status` uses the gh CLI's (GitHub's command-line tool) existing sign-in on MAIN and never reads, prints or stores a token.
