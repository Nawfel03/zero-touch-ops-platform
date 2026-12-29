# Zero-Touch Containerized App Deployment & Observability Platform

A single-node, zero-spend AWS Free Tier DevOps platform featuring automated GitHub Actions CI/CD, Nginx HTTPS termination, and a full metrics, logs, and alerting stack.

## Live Architecture
- **Networking:** Custom AWS VPC (`10.0.0.0/16`), public subnet, Internet Gateway, and locked-down Security Group (no NAT Gateway cost).
- **Compute & Domain:** Ubuntu 24.04 LTS EC2 instance with a 20 GiB `gp3` volume, 2 GB swap file, and DuckDNS auto-update on boot (`my-proj-2627.duckdns.org`).
- **Reverse Proxy & SSL:** Host-level Nginx routing `/` to the web app and `/grafana/` to Grafana over HTTPS with Let's Encrypt Certbot auto-renewal.
- **Observability Stack (Docker Compose):**
  - **Metrics:** Prometheus + Node Exporter (host) + cAdvisor (containers)
  - **Logs:** Loki + Promtail (Docker socket log discovery)
  - **Visualization:** Grafana (auto-provisioned Prometheus & Loki data sources)
  - **Alerting:** Alertmanager with a `TargetDown` Prometheus alert rule
- **CI/CD:** GitHub Actions (`deploy.yml`) automatically SSHs into EC2 on push to `main`, pulls updates, and runs `docker compose up -d`.

## Repository Structure
- `app/` — Static web application served by `ops-web`
- `monitoring/` — Configs for Prometheus, Alertmanager, Loki, Promtail, and Grafana provisioning
- `docker-compose.yml` — Orchestration for all 8 services with 7-day retention limits
- `.github/workflows/deploy.yml` — Zero-touch deployment workflow
