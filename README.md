# OCR Pipeline Dashboard

## What it does

This repo will hold a Grafana dashboard for the OCR pipeline running on MAIN. When finished it will have six panels: pages per minute, time per page, queue depth, rerouted pages, errors, and PR flow. You can view it on your phone over Tailscale.

## What you need

- Prometheus and Grafana running on the NAS (Dockge stack `lab`).
- The OCR pipeline running on MAIN.
- A Grafana login.
- Tailscale installed on your phone for remote viewing.

## How to import the dashboard

Coming in PR 2.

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
