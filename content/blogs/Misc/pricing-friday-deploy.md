---
title: "Pricing the Friday 5 PM Deployment as an option betting your weekend on outages"
subtitle: "957 real cloud outages show why your 'quick 1-line fix' costs $78.43 in weekend risk"
date: 2026-12-05T02:10:00+08:00
categories: ["misc"]
tags: ['finance', 'black-scholes', 'devops', 'statistics', 'data-analysis']
---

> Read the full 2-page paper here: [Pricing the Friday 5 PM Deployment (PDF)](/papers/pricing-friday-deploy/).
> Reproduce every number and chart yourself: [analyze_friday_deploy.py](/pricing-friday-deploy/analyze_friday_deploy.py).

Every Friday around 4:55 PM, someone says *"it's just a tiny 1-line config fix"* and pushes to production. Financially, deploying right before an unstaffed 48-hour weekend is the same thing as **selling a naked put option** with your own Saturday and Sunday posted as collateral.

I scraped **957 real production incidents** (876 resolved with valid duration) from the public Statuspage APIs of 21 major cloud and SaaS providers—GitHub, Cloudflare, OpenAI, Claude, Discord, Vercel, Figma, Reddit, npm, Snowflake, MongoDB, Twilio, and peers (2019–2026)—to measure what Friday outages actually look like, then priced a Friday deploy as a Black–Scholes Digital Put.

---

### The Short Version: What the Paper Shows

1. **Median outage time is a trap—the Friday tail explodes.**
   Friday incidents have almost the exact same *median* resolution time as Monday–Thursday incidents (1.94 h vs. 1.77 h, Mann–Whitney p = 0.654). But the 95th-percentile (P95) duration jumps to **92.72 hours**—**6.4× Tuesday's 14.40 hours**—because anything unresolved at Friday dusk sits across skeletal weekend shifts.
2. **Friday outages are 7.8× more likely to spill into the weekend.**
   **15.83%** of Friday incidents (19/120) stay active into Saturday or Sunday, compared to **2.36%** (16/678) on Monday–Thursday (Odds Ratio = 7.78, Fisher's exact p = 3.13 × 10⁻⁸). Conditional on a Friday incident happening, the 95% Weekend Value-at-Risk is **48.0 hours**—your entire weekend gone.
3. **A Friday 4:55 PM deploy is 41.7× pricier than Tuesday morning.**
   Valuing a 48-hour weekend at the official U.S. Bureau of Labor Statistics median hourly wage for Software Developers ($65.38/h → **$3,138.24** weekend notional), a calibrated Black–Scholes Digital Put costs **$1.88** on Tuesday 10:00 AM, **$78.43** for a rushed Friday 16:55 "1-line fix", and **$156.89** for a Friday 16:59 `git push --force`.

---

### Part 1: What 957 Real Cloud Outages Look Like

{{< figure src="/pricing-friday-deploy/fig1_friday_empirical.png" alt="Empirical P95 MTTR and weekend contagion rate by weekday" caption="Figure 1: Real cloud outages across 21 providers (876 resolved incidents, US-Eastern). Friday P95 MTTR hits 92.7 hours (6.4× Tuesday), and 15.8% of Friday incidents spill into Saturday–Sunday." >}}

| Start Day (US-Eastern) | Incidents | Median MTTR | P95 MTTR | Spills into Sat–Sun | 95% Weekend VaR |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mon | 155 | 1.93 h | 32.67 h | 2.1% | 0.0 h |
| Tue | 193 | 1.66 h | 14.40 h | 0.0% | 0.0 h |
| Wed | 188 | 1.76 h | 21.83 h | 1.7% | 0.0 h |
| Thu | 198 | 2.06 h | 34.77 h | 5.4% | 3.4 h |
| **Fri** | **138** | **1.94 h** | **92.72 h** | **15.8%** | **48.0 h** |

---

### Part 2: Pricing the Weekend Put

Treat system health S (starting at 100) as a Black–Scholes process. If health drops below an SLA strike K = 95 during the 48-hour weekend, PagerDuty fires and claims your weekend ($3,138.24 at the U.S. BLS median SWE wage of $65.38/h). The fair price of that binary "Cash-or-Nothing" Digital Put is simply the discounted weekend value times the risk-neutral breach probability.

One honest caveat before looking at the prices: public Statuspage APIs log *outages*, not how many times each company deployed that day. So while the **weekend spillover rates and 92.7 h P95 MTTR above are 100% empirical**, the per-deploy failure rate uses the DORA median Change Failure Rate (12%) plus two illustrative human-factor multipliers:
- **1.5×** for a rushed Friday 16:55 "1-line config fix"
- **3×** for a Friday 16:59 `git push --force`—forcing a remote branch history overwrite while bypassing normal code review and CI test safeguards.

{{< figure src="/pricing-friday-deploy/fig2_bs_premiums.png" alt="Black-Scholes weekend put premiums across five deployment scenarios" caption="Figure 2: Fair Black–Scholes Digital Weekend Put premiums (48h × BLS $65.38/h = $3,138.24 notional)." >}}

| Deployment Scenario | Ruin Prob. | Implied Vol. (σ) | Fair Weekend Put Premium |
| --- | ---: | ---: | ---: |
| Tue 10:00 (Small PR) | 0.06% | 21.5% | $1.88 |
| Thu 15:00 (Medium PR) | 0.65% | 27.9% | $20.35 |
| Fri 11:00 (Standard Release) | 1.32% | 31.2% | $41.26 |
| **Fri 16:55 (1-Line Fix, 1.5×)** | **2.50%** | **35.3%** | **$78.43** |
| **Fri 16:59 (`git push --force`, 3×)** | **5.00%** | **59.2%** | **$156.89** |

---

### Takeaway

Real cloud outages don't make Friday look worse at the median—they punish you in the tail (92.7 h P95 MTTR, 15.8% weekend spillover, and a 48-hour conditional 95% Weekend VaR). If a manager insists on a Friday 4:55 PM push, ask for the $78.43 weekend dinner premium up front—or close your laptop and ship on Tuesday morning for $1.88.
