# SLI / SLO / SLA — Measuring Reliability

> "You can't manage what you don't measure." SLIs, SLOs and SLAs turn *"is the service reliable?"* into numbers and into decisions. The framework comes from Google's SRE practice. (Sources: [SRE Book ch. 4](https://sre.google/sre-book/service-level-objectives/), [SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/))

## Table of Contents
1. [Definitions](#1-definitions)
2. [Choosing SLIs](#2-choosing-slis)
3. [Setting SLOs](#3-setting-slos)
4. [Error budgets](#4-error-budgets)
5. [Burn rate](#5-burn-rate)
6. [Alerting on SLOs](#6-alerting-on-slos)
7. [Prometheus implementation](#7-prometheus-implementation)
8. [Calculator (tested)](#8-calculator-tested)
9. [SLA — the business contract](#9-sla--the-business-contract)
10. [Pitfalls](#10-pitfalls)
11. [Interview Q&A](#11-interview-qa)
12. [Key takeaways](#12-key-takeaways)
13. [Sources](#sources)

---

## 1. Definitions

| Term | Meaning | Example |
|---|---|---|
| **SLI** — Service Level *Indicator* | A **measurement** of service behaviour; usually a ratio of good events to valid events | % of requests answered `<500` within 300 ms |
| **SLO** — Service Level *Objective* | An internal **target** for an SLI over a window | 99.9% of requests good over 30 days |
| **SLA** — Service Level *Agreement* | An external **contract** with consequences (credits, penalties) | "99.5% monthly uptime or 10% credit" |

```mermaid
flowchart LR
    SLI[SLI<br/>what we measure] --> SLO[SLO<br/>internal target]
    SLO --> SLA[SLA<br/>customer contract<br/>looser than SLO]
    SLO --> EB[Error budget<br/>1 - SLO]
    EB --> DEC{Budget left?}
    DEC -- yes --> SHIP[Ship features, take risks]
    DEC -- no --> FREEZE[Freeze launches,<br/>fix reliability]
```

Rule of thumb: **SLA ≤ SLO** in strictness. Set the SLO tighter than the SLA so you notice and react before you owe money.

## 2. Choosing SLIs

Pick indicators that reflect **user experience**, from the user's side of the system.

| Service type | Good SLIs |
|---|---|
| Request/response API | **Availability** (non-5xx / total), **latency** (% under threshold), correctness |
| Data pipeline | **Freshness** (age of data), coverage, throughput, correctness |
| Storage | **Durability**, availability, latency |
| Batch job | Success rate, completion within deadline |

Standard formula:

```
SLI = good events / valid events × 100%
```

Guidance from the SRE material:
- Use **percentiles, not averages** — averages hide the slow tail (p99 matters; a mean of 100 ms can hide 5% of requests at 3 s).
- Group requests by class (e.g. interactive vs bulk) rather than one blended number.
- Measure at the load balancer / client edge when possible — what users actually see.

## 3. Setting SLOs

- **100% is the wrong target** — it is unattainable, extremely costly, and leaves no room to change anything.
- Start from what users need and what you currently achieve; **tighten gradually**.
- Keep the SLO set **small** — a handful of meaningful SLOs beat dozens.
- Be explicit about the **window** (rolling 28/30 days is common).
- Tolerable downtime per period:

| SLO | Per 30 days | Per year |
|---|---|---|
| 99% | 7 h 12 min | 3 d 15 h |
| 99.5% | 3 h 36 min | 1 d 19 h |
| **99.9%** | **43.2 min** | 8 h 46 min |
| 99.95% | 21.6 min | 4 h 23 min |
| 99.99% | 4.3 min | 52.6 min |
| 99.999% | **26 s** | 5.3 min |

At five nines, a single slow incident response blows the whole budget — usually only worth it for the most critical systems.

## 4. Error budgets

```
Error budget = 1 − SLO
```

For a 99.9% SLO the budget is **0.1%** of requests (or 43.2 minutes of full outage per 30 days). The budget is a **shared currency** between product and reliability:

```mermaid
flowchart TD
    M[Measure SLI continuously] --> C[Compare with SLO]
    C --> B[Compute remaining error budget]
    B --> Q{Budget remaining?}
    Q -- plenty --> R[Release faster, run experiments, chaos tests]
    Q -- low --> S[Slow down, add tests, canary more]
    Q -- exhausted --> F[Feature freeze; only reliability work]
    R & S & F --> M
```

This control loop replaces arguments ("is it reliable enough?") with data.

## 5. Burn rate

**Burn rate** = how fast you consume the budget relative to the "exactly on target" pace.

```
burn rate = observed error ratio / allowed error ratio (1 − SLO)
```

For a 99.9% SLO over 30 days (from the SRE Workbook):

| Burn rate | Meaning | Budget exhausted in |
|---|---|---|
| 1 | Exactly on budget | 30 days |
| 2 | Twice as fast | 15 days |
| 10 | | 3 days |
| 1000 | Near-total outage | ~43 minutes |

Example: 1% of requests failing against a 99.9% SLO → burn rate = 0.01 / 0.001 = **10** → budget gone in 3 days.

## 6. Alerting on SLOs

The Workbook walks through six strategies, from naive to robust:

| # | Strategy | Problem |
|---|---|---|
| 1 | Error ratio ≥ SLO threshold over a short window (e.g. 10 min) | Very noisy; fires on tiny budget loss |
| 2 | Increase the alert window (e.g. 36 h) | Good precision, but slow detection and slow reset |
| 3 | Increment the alert duration (must hold for N minutes) | Misses short, severe spikes; poor recall |
| 4 | Alert on **burn rate** | Detection time tied to severity; slow burns missed |
| 5 | Multiple burn rates and severities | Good coverage, but resets slowly after recovery |
| 6 | **Multiwindow, multi-burn-rate** | **Recommended** — long window for significance, short window for fast reset |

Recommended configuration (99.9% SLO, 30 days):

| Severity | Long window | Short window | Burn rate | Budget consumed |
|---|---|---|---|---|
| **Page** | 1 h | 5 min | **14.4** | 2% |
| **Page** | 6 h | 30 min | **6** | 5% |
| **Ticket** | 3 days | 6 h | **1** | 10% |

Alert fires only when **both** windows exceed the burn rate: the long window shows it is significant, the short window shows it is *still happening* (so the alert clears quickly after the fix).

```mermaid
flowchart LR
    E[Error ratio] --> L{Long window<br/>burn ≥ N ?}
    E --> S{Short window<br/>burn ≥ N ?}
    L -- yes --> AND((AND))
    S -- yes --> AND
    AND --> P[Page / ticket]
```

Low-traffic services: a few failures can blow a threshold. Workbook options include generating synthetic traffic, combining services, or loosening the SLO.

## 7. Prometheus implementation

SLI as recording rules, then multiwindow burn-rate alert (99.9% SLO → error budget 0.001):

```yaml
groups:
- name: slo-http
  rules:
  # Error ratio over multiple windows
  - record: job:http_errors:ratio_rate5m
    expr: sum(rate(http_requests_total{job="api",code=~"5.."}[5m])) / sum(rate(http_requests_total{job="api"}[5m]))
  - record: job:http_errors:ratio_rate30m
    expr: sum(rate(http_requests_total{job="api",code=~"5.."}[30m])) / sum(rate(http_requests_total{job="api"}[30m]))
  - record: job:http_errors:ratio_rate1h
    expr: sum(rate(http_requests_total{job="api",code=~"5.."}[1h])) / sum(rate(http_requests_total{job="api"}[1h]))
  - record: job:http_errors:ratio_rate6h
    expr: sum(rate(http_requests_total{job="api",code=~"5.."}[6h])) / sum(rate(http_requests_total{job="api"}[6h]))

  # Fast burn: 14.4 × 0.001 = 0.0144
  - alert: ErrorBudgetFastBurn
    expr: job:http_errors:ratio_rate1h > (14.4 * 0.001) and job:http_errors:ratio_rate5m > (14.4 * 0.001)
    labels: { severity: page }
  # Slow burn: 6 × 0.001 = 0.006
  - alert: ErrorBudgetSlowBurn
    expr: job:http_errors:ratio_rate6h > (6 * 0.001) and job:http_errors:ratio_rate30m > (6 * 0.001)
    labels: { severity: page }
```

> The rules are a sketch following the Workbook's pattern; they were **not run** against a live Prometheus here. Metric and label names (`http_requests_total`, `code`) depend on your instrumentation. Dashboards in Grafana, signals from [OpenTelemetry](../OpenTelemetry/README.md).

## 8. Calculator (tested)

```python
def burn_rate(error_ratio, slo): return error_ratio / (1 - slo)
def days_to_exhaust(rate, window_days=30): return window_days / rate
def budget_consumed(rate, alert_window_h, window_days=30): return rate * alert_window_h / (window_days * 24)
def allowed_downtime_min(slo, window_days=30): return (1 - slo) * window_days * 24 * 60

assert round(days_to_exhaust(burn_rate(0.01, 0.999)), 1) == 3.0      # 1% errors → 3 days
assert round(budget_consumed(14.4, 1) * 100, 1) == 2.0               # page 1h  → 2%
assert round(budget_consumed(6, 6) * 100, 1) == 5.0                  # page 6h  → 5%
assert round(budget_consumed(1, 72) * 100, 1) == 10.0                # ticket 3d → 10%
assert round(allowed_downtime_min(0.999), 1) == 43.2                 # minutes / 30 d
```

These assertions were executed and pass; they reproduce the Workbook's table (2% / 5% / 10%).

## 9. SLA — the business contract

| | SLO | SLA |
|---|---|---|
| Audience | Engineering / product | Customers |
| Consequence of miss | Reprioritise work | Credits / penalties / legal |
| Strictness | Tighter | Looser |
| Changes | Often | Rarely, contractually |

Example: SLO 99.95%, SLA 99.9% → ~21 min of "early warning" per month before money is owed.

Also: **SLO ≠ internal objective for every component** — in a chain of dependencies, availabilities multiply (three 99.9% services in series ≈ 99.7%).

## 10. Pitfalls

| Pitfall | Fix |
|---|---|
| Averages instead of percentiles | Use histograms / p95 / p99 |
| Too many SLOs | Keep a few per user journey |
| SLOs set to what's convenient to measure | Start from user-visible behaviour |
| Aiming for 100% | Define an error budget and use it |
| Paging on every error spike | Page on **burn rate**, ticket on slow burn |
| SLA = SLO | Leave margin |
| No consequence when budget is exhausted | Agree a policy (freeze, reliability sprint) beforehand |
| Ignoring dependencies | Account for upstream/downstream SLOs |

## 11. Interview Q&A

**Q: SLI vs SLO vs SLA?**
SLI is the measurement; SLO the internal target for it; SLA the external contract with penalties — and usually weaker than the SLO.

**Q: What is an error budget and what's it for?**
`1 − SLO`. The allowed unreliability; it balances feature velocity against stability and drives release/freeze decisions.

**Q: How do you alert on an SLO?**
Multiwindow, multi-burn-rate alerts: page when e.g. burn ≥ 14.4 over 1 h *and* 5 min; ticket for slow burns.

**Q: What does burn rate 1 mean?**
Consuming the budget at exactly the rate that exhausts it at the end of the window.

**Q: Why not alert at "error rate > SLO"?**
Too noisy (tiny blips), and low precision/recall tradeoffs; burn rate ties urgency to budget impact.

**Q: Why percentiles over averages?**
Averages hide tail latency, which real users experience.

## 12. Key takeaways
- **SLI = measure, SLO = target, SLA = contract** (SLA looser).
- **Error budget = 1 − SLO**; it's the lever for velocity vs stability.
- Don't chase 100%; **99.9% ≈ 43 min/month**.
- **Alert on burn rate** with **multiple windows**: 14.4 (1h/5m), 6 (6h/30m), 1 (3d/6h).
- Choose SLIs from the **user's** perspective; use **percentiles**.

---

## Sources
- Google SRE Book, ch. 4 *Service Level Objectives* — <https://sre.google/sre-book/service-level-objectives/>
- Google SRE Workbook, *Alerting on SLOs* — <https://sre.google/workbook/alerting-on-slos/>
- Google SRE Workbook, *Implementing SLOs* — <https://sre.google/workbook/implementing-slos/> (URL checked, page not used for content)

> **Note on provenance:** The SLI/SLO/SLA definitions, percentile guidance, error-budget loop, burn-rate table (1/2/10/1000), the six alerting strategies and the recommended 14.4/6/1 multiwindow table (2%/5%/10%) come from the SRE Book and Workbook pages fetched. No diagrams could be reused from those pages, so all diagrams are Mermaid sketches by the author. The downtime table, Prometheus rules, SLA margin example, pitfalls and Q&A are general knowledge/author synthesis. The Python calculator was run and passes; the Prometheus YAML was not run.
