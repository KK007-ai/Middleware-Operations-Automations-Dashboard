<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=210&section=header&text=Middleware%20Operations%20Automations&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=IBM%20MQ%20%C2%B7%20ACE%20%C2%B7%20Kafka%20%C2%B7%20Prometheus%20%C2%B7%20Grafana&descAlignY=58&descSize=18" alt="Middleware Operations Automations Dashboard banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=780&lines=8+Bash+automations+for+IBM+MQ%2C+ACE+and+Kafka;10+Queue+Managers+%C2%B7+10+Integration+Servers;Status%2C+metrics%2C+alerts+and+architecture+in+one+page;Prometheus+%2B+Grafana+setup+guide+included" alt="Typing animation" />

<br/>

![Bash](https://img.shields.io/badge/Bash-4.4%2B-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![IBM MQ](https://img.shields.io/badge/IBM%20MQ-10%20QMGRs-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![ACE](https://img.shields.io/badge/IBM%20ACE-10%20Servers-1F70C1?style=for-the-badge&logo=ibm&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-Lag%20Monitor-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Dashboard](https://img.shields.io/badge/Dashboard-Single%20HTML%20file-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Data-Simulated%20until%20metrics.json-9a6700?style=for-the-badge)

### 🚀 [**Open the live dashboard**](https://kk007-ai.github.io/Middleware-Operations-Automations-Dashboard/)

</div>

---

## 📑 Table of contents

| | | |
|---|---|---|
| 1. [Overview](#overview) | 6. [Severity and thresholds](#severity) | 11. [Prometheus + Grafana](#observability) |
| 2. [Quick start](#quickstart) | 7. [Dashboard guide](#dashboard) | 12. [Known limitations](#limitations) |
| 3. [Screenshots](#screenshots) | 8. [Run on GitHub Pages](#pages) | 13. [Security](#security) |
| 4. [Environment](#environment) | 9. [Run the scripts](#scripts) | 14. [Roadmap and contributing](#roadmap) |
| 5. [Architecture and the 8 tasks](#architecture) | 10. [Live data (`metrics.json`)](#livedata) | 15. [Author](#author) |

---

<a id="overview"></a>
## ✨ Overview

Two parts that work together:

| Part | What it is | Where |
|---|---|---|
| 🛠️ **Bash automations** | 8 commented scripts that check, analyse, deploy and alert on IBM MQ, IBM ACE and Kafka | **Scripts** tab of the dashboard |
| 📊 **Operations dashboard** | One self-contained HTML page: status, metrics, architecture and a Prometheus + Grafana setup guide | `index.html` |

**Highlights**

- 🎨 Glass-style UI, 3D tilt cards, animated hero, light and dark theme
- 🧪 Almost every script line is commented, so the scripts double as a learning resource
- 🚦 One severity model everywhere: exit code `0` = OK, `1` = WARNING, `2` = CRITICAL
- 🔌 Works offline as a single file, no build step, no dependencies
- ⌨️ Keyboard shortcuts, task search and filters, copy buttons on every script and config

> ⚠️ **Data note:** the dashboard shows **simulated sample data** until it finds a real `metrics.json` next to it (see [Live data](#livedata)). The top-bar badge shows **Simulated data**, **Live data** or **Stale data**.

---

<a id="quickstart"></a>
## ⚡ Quick start

| Goal | Steps |
|---|---|
| 👀 **See the dashboard** | Open `index.html` in a browser, or use the [live demo](https://kk007-ai.github.io/Middleware-Operations-Automations-Dashboard/) |
| 📜 **Get the scripts** | Dashboard → **Scripts** tab → **Copy** → save as the filename shown → `chmod +x` |
| 📡 **Get real data** | Run Task 8 (`middleware_framework.sh`) on a schedule and serve `metrics.json` next to `index.html` |
| 📈 **Add Grafana** | Dashboard → **Metrics** → **Prometheus + Grafana setup** |

---

<a id="screenshots"></a>
## 🖼️ Screenshots

> Images are in `docs/screenshots/`. Upload that folder to the repository so they show here.

| Dashboard | Metrics |
|:---:|:---:|
| <img src="docs/screenshots/01-dashboard.png" alt="Dashboard page" width="460"/> | <img src="docs/screenshots/02-metrics.png" alt="Metrics page" width="460"/> |
| **Architecture** | **Prometheus + Grafana guide** |
| <img src="docs/screenshots/03-architecture.png" alt="Architecture page" width="460"/> | <img src="docs/screenshots/04-prometheus-grafana-guide.png" alt="Setup guide" width="460"/> |

<details>
<summary>Script view</summary>

<img src="docs/screenshots/05-script-view.png" alt="Script with line-by-line comments" width="700"/>
</details>

---

<a id="environment"></a>
## 🏗️ Environment covered

| Component | Names used in scripts, dashboard and configs |
|---|---|
| 🟩 **IBM MQ queue managers (10)** | `QMGR1`, `QMGR2`, `QMGR3`, `QMGR4`, `QMGR5`, `QMGR6`, `QMGR7`, `QMGR8`, `QMGR9`, `QMGR10` |
| 🟦 **ACE integration node** | `ACENODE1` |
| 🟦 **ACE integration servers (10)** | `SERVER1` to `SERVER10` |
| 🟧 **Kafka** | one broker, consumer group `my-group` |

**Queues defined on every queue manager (5)**

| Queue | Type | Purpose |
|---|---|---|
| `APP.ORDERS.IN` | Local | Inbound orders |
| `APP.PAYMENTS.IN` | Local | Payment requests |
| `APP.INVENTORY.OUT` | Local | Stock updates |
| `APP.NOTIFY.OUT` | Local | E-mail / SMS notifications |
| `APP.DEAD.LETTER` | Dead letter | Undeliverable messages |

> Host names, ports and the consumer group are **examples**. Replace them with your own.

---

<a id="architecture"></a>
## 🧭 Architecture and the 8 tasks

### Automation architecture

Cron or Jenkins starts the framework (Task 8). The framework runs the checks (Tasks 1 to 5), writes a report and `metrics.json`, and calls the alert script (Task 7). The deployment script (Task 6) runs **on demand**, normally from Jenkins.

```mermaid
flowchart LR
    subgraph TR["⏱️ Triggers"]
        C["Cron<br/>every 5 min"]
        J["Jenkins CI"]
        G["Git repo"]
    end
    subgraph OR["🎛️ Orchestrate"]
        F["Task 8<br/>middleware_framework.sh"]
    end
    subgraph CK["🔍 Monitor"]
        T1["Task 1 MQ Health"]
        T2["Task 2 Queue Depth"]
        T3["Task 3 ACE Health"]
        T4["Task 4 Kafka Lag"]
        T5["Task 5 Log Analyzer"]
    end
    subgraph DP["🚀 Deliver"]
        T6["Task 6 Deploy<br/>on demand"]
    end
    subgraph SY["🖥️ Target systems"]
        MQ[("IBM MQ<br/>QMGR1 to QMGR10")]
        ACE[("ACE node<br/>SERVER1 to SERVER10")]
        K[("Kafka broker")]
        L[("Log files")]
    end
    subgraph AL["🚨 Report and alert"]
        R["Report file<br/>+ metrics.json"]
        T7["Task 7 alert.sh"]
        E["E-mail"]
        SN["ServiceNow"]
    end
    C --> F
    J --> F
    G --> F
    J --> T6
    F --> T1 & T2 & T3 & T4 & T5
    T1 --> MQ
    T2 --> MQ
    T3 --> ACE
    T4 --> K
    T5 --> L
    T6 --> ACE
    F --> R --> T7
    T7 --> E
    T7 --> SN
    classDef trig fill:#8250df22,stroke:#8250df,color:#8250df
    classDef chk fill:#1a7f3722,stroke:#1a7f37
    classDef alert fill:#cf222e22,stroke:#cf222e
    class C,J,G trig
    class T1,T2,T3,T4,T5,T6 chk
    class T7,E,SN alert
```

### Alert flow

```mermaid
sequenceDiagram
    autonumber
    participant Cron
    participant FW as Framework Task 8
    participant CH as Checks Tasks 1 to 5
    participant AL as alert.sh Task 7
    participant SN as ServiceNow
    Cron->>FW: start, flock blocks overlapping runs
    FW->>CH: run each check with a 60 s timeout
    CH-->>FW: exit code 0, 1 or 2 plus first output line
    FW->>FW: write report file and metrics.json
    alt severity changed since last run
        FW->>AL: WARNING or CRITICAL
        AL->>AL: send e-mail
        AL->>SN: create incident, CRITICAL only
    else unchanged
        FW-->>Cron: no new alert, de-duplicated
    end
```

### The 8 tasks at a glance

| # | Task | Script | Bash concepts | Run by |
|:-:|---|---|---|---|
| 1 | 🟢 MQ Health Check | `mq_health_check.sh` | variables, arrays, functions, loops, conditions | Task 8 |
| 2 | 🟢 Queue Depth Monitoring | `queue_depth.sh` | `grep`, `awk`, `sed`, parsing | Task 8 |
| 3 | 🟢 ACE Health Monitoring | `ace_health.sh` | exit codes, process checks, `trap` | Task 8 |
| 4 | 🟢 Kafka Monitoring | `kafka_lag.sh` | functions, command execution, thresholds | Task 8 |
| 5 | 🟠 Log Analyzer | `log_analyzer.sh` | regular expressions, log parsing | Task 8 or alone (e.g. hourly) |
| 6 | 🔵 Automated Deployment | `deploy.sh` | functions, backups, validation, rollback | On demand, Jenkins |
| 7 | 🔴 Email and ServiceNow Alerts | `alert.sh` | REST API, `curl`, JSON | Task 8 |
| 8 | 🟣 Complete Middleware Framework | `middleware_framework.sh` | cron, Jenkins, Git, reporting | Cron, Jenkins |

Open a task for details. Full line-by-line comments are in the **Scripts** tab.

<details>
<summary><b>🟢 Task 1 · MQ Health Check</b> · <code>mq_health_check.sh</code></summary>

| | |
|---|---|
| **Purpose** | Confirms every queue manager `QMGR1` to `QMGR10` is `Running` |
| **How it works** | Loops over an array, runs `dspmq -m <qm>`, extracts `STATUS(...)` with `sed`, compares with `Running` |
| **Exit codes** | `0` all running · `2` at least one not running |
| **Output** | One line per queue manager, also appended to `/tmp/mq_health.log` |

```bash
./mq_health_check.sh
```
</details>

<details>
<summary><b>🟢 Task 2 · Queue Depth Monitoring</b> · <code>queue_depth.sh</code></summary>

| | |
|---|---|
| **Purpose** | Shows current and maximum depth of the `APP.*` queues on all 10 queue managers |
| **How it works** | Sends `DISPLAY QLOCAL(APP.*) CURDEPTH MAXDEPTH` to `runmqsc`, extracts values with `grep -o` and `sed`, calculates the percentage with `awk` |
| **Threshold** | Row is marked `WARN` at 70 % or more of maximum depth |
| **Output** | `QMGR  QUEUE  cur/max  percent  state` |
| **Note** | The script prints the state but returns exit code `0`; see [Known limitations](#limitations) |

```bash
./queue_depth.sh
```
</details>

<details>
<summary><b>🟢 Task 3 · ACE Health Monitoring</b> · <code>ace_health.sh</code></summary>

| | |
|---|---|
| **Purpose** | Checks the ACE node process and all 10 integration servers |
| **How it works** | `pgrep` for the node service, one `mqsilist` call, then a loop that looks for `'SERVERn' ... is running` and collects stopped servers in an array |
| **Exit codes** | `0` all 10 running · `2` node down, `mqsilist` failed, or any server stopped |
| **Output** | `CRITICAL: 2/10 stopped: SERVER4 SERVER7` or `OK: ACENODE1 and 10/10 integration servers running` |

```bash
./ace_health.sh ACENODE1
```
</details>

<details>
<summary><b>🟢 Task 4 · Kafka Monitoring</b> · <code>kafka_lag.sh</code></summary>

| | |
|---|---|
| **Purpose** | Calculates total consumer-group lag |
| **How it works** | Runs `kafka-consumer-groups.sh --describe`, sums the `LAG` column with `awk` |
| **Thresholds** | WARNING at 1000 or more · CRITICAL at 5000 or more |
| **Exit codes** | `0` OK · `1` WARNING · `2` CRITICAL |

```bash
BROKER=kafkahost:9092 ./kafka_lag.sh my-group
```
</details>

<details>
<summary><b>🟠 Task 5 · Log Analyzer</b> · <code>log_analyzer.sh</code></summary>

| | |
|---|---|
| **Purpose** | Finds the most frequent MQ error codes and the number of errors per hour |
| **How it works** | Reads the log line by line, matches `date time LEVEL [COMPONENT] AMQxxxx` with `[[ =~ ]]`, counts codes in an associative array, prints the top 10, then groups `ERROR` lines by hour |
| **Exit codes** | `3` if the log file cannot be read, otherwise `0` |

```bash
./log_analyzer.sh /var/log/mq/AMQERR01.LOG
```
</details>

<details>
<summary><b>🔵 Task 6 · Automated Deployment</b> · <code>deploy.sh</code></summary>

| | |
|---|---|
| **Purpose** | Deploys a `.bar` file to all 10 integration servers safely |
| **Steps** | 1 validate (file exists, `.bar`, archive test) → 2 backup with `tar` → 3 arm the rollback trap → 4 copy → 5 `mqsideploy` to `SERVER1` ... `SERVER10` |
| **Safety** | Any error after the backup restores it automatically |

```bash
./deploy.sh MyApp.bar
```
</details>

<details>
<summary><b>🔴 Task 7 · Email and ServiceNow Alerts</b> · <code>alert.sh</code></summary>

| | |
|---|---|
| **Purpose** | Sends an e-mail and opens a ServiceNow incident for critical alerts |
| **How it works** | `mail` for every alert; for `CRITICAL` a JSON body is POSTed to `/api/now/table/incident` with `curl -u` |
| **Secrets** | `SN_USER` and `SN_PASS` come from environment variables, never from the script |

```bash
export SN_USER=... SN_PASS=...
./alert.sh CRITICAL "QMGR3 queue depth above 90%"
```
</details>

<details>
<summary><b>🟣 Task 8 · Complete Middleware Framework</b> · <code>middleware_framework.sh</code></summary>

| | |
|---|---|
| **Purpose** | Runs Tasks 1 to 5, writes the report and `metrics.json`, raises alerts |
| **Reliability** | Lock file (`flock`) stops overlapping runs · 60 s `timeout` per check · exit code above 2 counts as critical |
| **Alert de-duplication** | Alerts only when overall severity **changes** (state file `.last_state`) |
| **Output** | `reports/report_<date>.txt` and `metrics.json` (atomic rename) in `WEB_DIR` |
| **Housekeeping** | Reports older than 14 days are deleted |

```cron
*/5 * * * * /opt/mw/middleware_framework.sh >> /var/log/mw_cron.log 2>&1
```
Jenkins: run `sh '/opt/mw/middleware_framework.sh'` in a pipeline stage. A non-zero exit fails the build.
</details>

---

<a id="severity"></a>
## 🚦 Severity and thresholds

| Level | Exit code | Colour | Meaning |
|:---:|:---:|:---:|---|
| ✅ OK | `0` | 🟩 green | Everything healthy |
| ⚠️ WARNING | `1` | 🟨 amber | Needs attention soon |
| 🔥 CRITICAL | `2` | 🟥 red | Act now, incident created |

| Metric | WARNING | CRITICAL | Where applied |
|---|:---:|:---:|---|
| Queue depth (percent of max) | 70 % | 90 % | Task 2 marks 70 %; 90 % is used by the dashboard and the Prometheus alert |
| Kafka consumer lag (messages) | 1000 | 5000 | Task 4, dashboard, Prometheus alert |
| ACE integration server | n/a | not running | Task 3 |
| MQ queue manager | n/a | not `Running` | Task 1 |
| Downtime per 30 days (sample panel) | 30 min | above 43 min (99.9 % SLA) | Dashboard |

---

<a id="dashboard"></a>
## 🖥️ Dashboard guide

| Tab | What you see |
|---|---|
| **Dashboard** | Status banner, 3D hero, key numbers, the 10 queue managers, the 10 servers, queue table, architecture diagram, searchable and filterable task cards |
| **Scripts** | All 8 scripts with comments and a copy button |
| **Metrics** | Grafana-style panels (throughput, queue depth, 10 × 5 heatmap, gauges, Kafka lag, server grid, heap, downtime, incident timeline) and the Prometheus + Grafana guide |
| **Architecture** | Automation diagram, observability diagram, task table |

**Features**

- 🖱️ Click any `QMGR` or `SERVER` chip for a detail dialog: runbook, first command, **Acknowledge alerts**, **Maintenance window**
- 🔍 Task search and All / OK / WARN / CRIT filters
- 🕒 Metrics range buttons (1 h, 6 h, 24 h) and **Live refresh** every 3 s (simulated data)
- 📋 **Copy CSV** copies the task table to the clipboard
- 🌗 **Theme** switches light and dark
- 🧾 **Update task table** box on the Metrics tab accepts a JSON array of 8 rows

**Keyboard shortcuts**

| Keys | Action |
|---|---|
| `/` | Go to the dashboard and focus search |
| `g` then `h` / `s` / `m` / `a` | Dashboard / Scripts / Metrics / Architecture |

---

<a id="pages"></a>
## 🌐 Run on GitHub Pages

GitHub shows HTML as source code, so enable **Pages** to see it running.

1. Name the file **`index.html`** and keep it in the repository root.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save**.
3. After 1 to 2 minutes open `https://kk007-ai.github.io/Middleware-Operations-Automations-Dashboard/`

| Problem | Fix |
|---|---|
| 404 | Wait a few minutes; check the file is exactly `index.html` in the root |
| Old version shown | Hard refresh: `Cmd+Shift+R` or `Ctrl+Shift+R` |
| Blank page | Check the uploaded file ends with `</html>` |

> GitHub Pages is only a **demo host**: it serves static files, so a `metrics.json` there changes only when you commit. For real monitoring, host `index.html` on an internal web server (for example nginx) in the folder Task 8 writes to.

---

<a id="scripts"></a>
## ▶️ Run the scripts

```bash
chmod +x scripts/*.sh            # make the scripts executable
./scripts/mq_health_check.sh     # run one check
echo $?                          # 0 OK, 1 WARNING, 2 CRITICAL
./scripts/middleware_framework.sh   # run everything
```

| Requirement | Used by |
|---|---|
| Bash 4.4 or newer | all scripts (arrays, associative arrays) |
| IBM MQ tools `dspmq`, `runmqsc` | Tasks 1, 2 |
| ACE tools `mqsilist`, `mqsideploy` | Tasks 3, 6 |
| Kafka CLI `kafka-consumer-groups.sh` | Task 4 |
| `curl`, `mail` | Task 7 |
| `flock`, `timeout`, `pgrep`, `tar`, `unzip` | Tasks 3, 6, 8 |

---

<a id="livedata"></a>
## 📡 Live data (`metrics.json`)

Task 8 writes `metrics.json`. When the dashboard finds it in the **same folder**, it switches from simulated to live data and re-reads it every 15 seconds.

```json
{
  "generated": "2026-12-04T10:15:00+05:30",
  "tasks": [
    ["OK",   "10:15", 1, 3, "mq_health_check.sh", "OK QMGR1"],
    ["WARN", "10:15", 1, 2, "queue_depth.sh",     "QMGR3 APP.ORDERS.IN 74%"]
  ],
  "incidents": [
    ["09:12", "CRIT", "Kafka lag 5,240", "INC0012345", "resolved in 12 min"]
  ]
}
```

| Field | Format |
|---|---|
| `tasks[]` | `[status, last run, runs in 24 h, average seconds, label, value]`; status is `OK`, `WARN` or `CRIT`; **row 1 updates Task 1, row 2 updates Task 2, and so on** |
| `incidents[]` | `[time, severity, description, ticket, note]` (optional) |
| `generated` | ISO timestamp; older than 15 minutes shows **Stale data** |

Task 8 writes 5 rows (Tasks 1 to 5). Tasks 6 to 8 keep their sample rows.

---

<a id="observability"></a>
## 📈 Prometheus + Grafana

The **Metrics → Prometheus + Grafana setup** section has copy-ready commands and configs in nine tabs.

```mermaid
flowchart LR
    EXP["Exporters<br/>mq_prometheus :9157<br/>ACE metrics :9401-9410<br/>kafka_exporter :9308<br/>node_exporter :9100"] -->|"pull every 15 s"| P["Prometheus<br/>TSDB and rules"]
    P -->|"firing alerts"| AM["Alertmanager"]
    AM --> EM["E-mail"]
    AM --> SN2["ServiceNow"]
    P -->|"PromQL"| GR["Grafana<br/>refresh 5 s"]
    GR --> OP["Operators"]
    classDef p fill:#e6522c22,stroke:#e6522c
    classDef g fill:#f4680022,stroke:#f46800
    class P p
    class GR g
```

| Tab | Contents |
|---|---|
| Flow | Animated diagram, 7 numbered steps, timing table |
| Install | Order of work, host table, install scripts for Prometheus, Alertmanager, Grafana |
| Servers | MQ, ACE, Kafka and host exporter configuration |
| Automate | `create_queues.mqsc`, `setup_mq_exporter.sh`, `rollout_all.sh`, `setup_ace_metrics.sh` |
| Prometheus | `prometheus.yml` for 10 QMGRs and 10 servers, `alerts.yml`, `alertmanager.yml` |
| Grafana | Data source and dashboard provisioning |
| Dashboard | Complete Grafana dashboard JSON (8 panels, `qmgr` and `queue` variables) |
| Verify | Test commands and troubleshooting table |
| PromQL | Ready-made queries per panel |

| Host | Runs | Ports |
|---|---|---|
| `monhost` | Prometheus, Alertmanager, Grafana | 9090, 9093, 3000 |
| `qmgr1-host` ... `qmgr10-host` | `QMGR1` ... `QMGR10`, `mq_prometheus`, `node_exporter` | 9157, 9100 |
| `acehost` | `ACENODE1`, `SERVER1` ... `SERVER10` | 9401 ... 9410, 9100 |
| `kafkahost` | Kafka, `kafka_exporter` | 9308, 9100 |

---

<a id="limitations"></a>
## 🧱 Known limitations

Please read these before relying on the project.

- **Sample data:** without `metrics.json`, every number is simulated. With `metrics.json`, only the status banner, task cards, status table and counts use real values. **Charts, the heatmap, gauges and server panels stay simulated.** For real charts use the Prometheus + Grafana setup.
- **Task 2 exit code:** `queue_depth.sh` prints `WARN` but exits `0`, so the framework records it as OK. The Prometheus depth alerts cover this, or the script can be changed to exit `1` or `2`.
- **Task 6 and Task 7:** the framework does not run deployment, and `metrics.json` has no rows for them.
- **Version-dependent items:** MQ exporter flags, authority lists, metric names (for example `ibmmq_queue_depth`) and the ACE metrics step depend on your product versions. Check them with `curl localhost:9157/metrics` and the vendor documentation.
- **Not tested on real systems:** the scripts and configs are provided as a starting point and have not been run against a live MQ, ACE or Kafka environment.
- **Examples only:** host names, ports, queue sizes, software versions and `my-group` are placeholders.

---

<a id="security"></a>
## 🔐 Security

- Never commit passwords, tokens or real host names to a **public** repository
- Keep `SN_USER`, `SN_PASS` and SMTP credentials in environment variables or a vault
- Use a **read-only** monitoring user for MQ and keep deployment rights separate
- Do not commit a real `metrics.json` that exposes internal system details
- Put the dashboard behind a login when it shows real data

---

<a id="roadmap"></a>
## 🗺️ Roadmap and contributing

- [ ] Fix Task 2 so it returns exit code `1` / `2` at the 70 % / 90 % levels
- [ ] `--help`, `--dry-run` and `--verbose` flags for every script
- [ ] More MQ checks: channel and listener status, oldest message age, dead-letter depth
- [ ] More ACE checks: message-flow state, JVM heap per server
- [ ] More Kafka checks: under-replicated and offline partitions
- [ ] Unit tests with `bats-core` and `shellcheck` in Jenkins
- [ ] Real Prometheus data in the dashboard charts

Issues and pull requests are welcome. Please keep scripts commented line by line, and test with `shellcheck` before opening a pull request. Add a `LICENSE` file to state the terms of use.

---

<a id="author"></a>
## 👤 Author

**Kaushal Kushwaha** · [@KK007-ai](https://github.com/KK007-ai)

<div align="center">

⭐ If this project helps you, please give it a star.

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=110&section=footer" alt="footer" />

</div>
