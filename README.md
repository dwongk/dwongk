# Test Automation Architect (SDET)

Building resilient CI/CD, Python/pytest frameworks, and observability
tooling with AI — currently running nearly 4,000 page-level regression
tests daily across three production websites in about 6 minutes, on a
$0/month serverless stack.

**Open to engineering & automation roles** ·
[LinkedIn](https://www.linkedin.com/in/dalewongk)

[![Daily regression reports and Grafana observability dashboards](https://dwongk.github.io/regression-tester-dashboards.png)](https://regression-reports.pages.dev)

*Live snapshot: 3,954/3,954 checks passing in about 6 minutes. The 3 canary failures are intentional fault-injection probes proving reporting and alerting stay healthy.*

## Live demos

- **[Regression tester portfolio](https://dwongk.github.io/regression-tester.html)** —
  architecture, design decisions, and what the system has caught
- **[Live regression reports](https://regression-reports.pages.dev)** —
  daily run KPIs, failure triage by error signature, Allure history
- **[Grafana dashboard](https://azurecatamaran3596.grafana.net/public-dashboards/bef3914ede7047e4a25df591efe9b669)** —
  run, job, and container observability with alerting

> Repo note: [daily-regression-tester](https://github.com/dwongk/daily-regression-tester) is the sanitized public architecture; the daily runner itself stays private, keeping credentials and operational detail out of the public code.

## Design trade-offs

- **Pinned-commit baselines over live-only checks** — failures correlate to the source changes since the baseline, so triage starts from what changed, not from scratch.
- **Failure triage by error signature over raw failure lists** — recurring failures group together across recent runs, so new breakage stands out from known noise.
- **Push-based metrics and a reporting canary over scraping ephemeral runners** — observability survives runner teardown, and the canary proves the reporting path itself is alive.
- **R2 intra-run handoffs over Actions artifacts** — parallel legs pass results through object storage, avoiding metered artifact storage and its accrual limits.
- **AI-assisted iteration with human architectural review** — AI accelerates implementation, dashboard, and analysis work; design decisions, verification, and merges stay human-reviewed. (MS in Data Science; ML applied to test automation.)

## Tech stack

- **Testing:** Python, pytest, Selenium, API/UI/regression/performance testing, Allure
- **CI/CD:** GitHub Actions, Jenkins (Configuration as Code), Docker, distributed test execution
- **Observability:** Grafana, Prometheus, Elasticsearch/Kibana
- **Cloud:** Cloudflare Workers/R2/Pages, AWS
- **Also:** MS in Data Science — machine learning applied to test automation

Writing: [Amusing Muse](https://amusingmuseai.wordpress.com/) — notes on AI-assisted engineering and building with an agent.
