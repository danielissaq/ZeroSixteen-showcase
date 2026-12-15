<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/banner_dark.svg">
  <img alt="ZeroSixteen. Evidence first security assessment." src="docs/brand/banner_light.svg" width="100%">
</picture>

<br>

**ZeroSixteen** maps a network you are authorized to test, verifies what it finds with safe probes, and hands you a signed report that anyone can check and, with the same build, rebuild byte for byte from the collected evidence.

It is built for penetration testers, consultancies and internal security teams who have to stand behind every line of a report.

> **This repository is a product showcase.** ZeroSixteen is proprietary software. The source code is private and is not included here. See [Status](#status-and-validation) for what has and has not been validated yet.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/overview_dark.png">
  <img alt="The ZeroSixteen assessment overview: summary cards with the open findings by severity, findings at each collection, assessment progress, findings that need attention and open findings by host" src="docs/screenshots/overview_light.png" width="100%">
</picture>

<sub>Every screenshot and the example report use synthetic lab data on private addresses.</sub>

## Why it is different

Most scanners produce a list. ZeroSixteen produces a claim you can check.

| | |
|:---|:---|
| **Every finding cites evidence** | A finding is reported only with references to the collected evidence it rests on. Each one states its basis (observed, inferred or hypothesis) and a confidence with a documented meaning. |
| **Evidence is chained** | Every scan, import, probe result and triage decision is SHA 256 hashed and chained to the item before it. Changing anything breaks every link after it. |
| **Reports are signed and replayable** | Each report carries an Ed25519 signature that can be checked offline. Replay rebuilds a report from its evidence in an empty workspace and compares the bytes. |
| **Three claims, kept apart** | Evidence integrity, report authenticity and factual correctness are stated separately. A valid signature never pretends a finding is true. |
| **Scope is enforced, twice** | Targets are checked against the authorized scope when a job is submitted and again when it runs, and every verification probe checks the address again at the moment it connects. |
| **Safe by design** | No exploitation, no credential guessing, no shells, no stealth. An optional local AI can review findings but can never run anything. |

## Key capabilities

**Discover.** Scan a target inside the authorized scope or import saved Nmap XML. Hosts and services are recorded with the evidence they came from, and a later complete scan that no longer sees a port marks it closed.

**Verify.** Safe probes (TLS handshakes, ordinary HTTP requests, service banners) turn hypotheses into observations and record exactly what they saw.

**Assess.** Deterministic rules produce findings with rationale, remediation, a manual verification step and known false positives, mapped to MITRE ATT&CK where it applies.

**Triage.** Mark a finding as a false positive or an accepted risk with a required reason and an optional review date. Every decision is chained evidence with its author and time, and it never edits or hides the finding.

**History.** Compare any two collections. Findings are sorted into new, resolved, persistent and unverified, so a rescan shows what actually changed.

**Review.** An optional local AI council reviews findings on the same machine. Its answers are checked against the evidence, rejected if they cite anything that does not exist, and always labelled as AI generated.

**Prove.** Generate a client report (HTML or offline PDF) with an executive summary, technical findings grouped by issue, a remediation plan and the triage record. Export to JSON, SARIF 2.1.0, STIX 2.1, DefectDojo and CSV. Every output is redacted, signed and replayable.

**Keep or let go.** Archive an assessment as a signed bundle that verifies offline, delete it with an accountable record of what existed, and apply retention rules that always archive before they delete.

## How it works

```mermaid
flowchart LR
  D["Discover<br/>scan or import"] --> V["Verify<br/>safe probes"]
  V --> A["Assess<br/>rules and triage"]
  A --> R["Review<br/>optional local AI"]
  R --> P["Prove<br/>signed reports"]
  D -.-> L[("Evidence ledger<br/>hash chained")]
  V -.-> L
  A -.-> L
  L -.-> P
```

The five stages are the dashboard's navigation, in the order the work is done. Everything each stage collects or decides is added to the evidence ledger, and reports are built from the ledger alone.

## Architecture at a glance

```mermaid
flowchart TB
  subgraph M["The operator's machine"]
    UI["Dashboard and command line<br/>local only"] --> E["Assessment engine<br/>collect, verify, assess"]
    E --> G["Scope guard<br/>checks every connection"]
    E --> L[("Evidence ledger")]
    L --> RP["Report service<br/>build, sign, replay"]
    AI["Local AI review<br/>optional, advisory"] -.-> L
  end
  G --> T["Targets inside the<br/>authorized scope"]
```

* **Local first.** Everything runs on the operator's machine. There is no cloud service, account or telemetry, and it needs no internet connection.
* **One source of truth.** Reports, exports, history and archives are all derived from the evidence ledger, which is why they can be verified and rebuilt.
* **Dashboard.** Light and dark themes with a system setting, keyboard accessible, and usable without JavaScript. Severity is shown the same way everywhere, as a label with a colour marker, and the open findings breakdown can be viewed as a bar or a donut. It listens only on the local machine.

## Example report

A complete client report generated from the synthetic lab data: [**example_report.pdf**](examples/example_report.pdf) (6 pages).

<p>
  <img alt="Example report, cover page" src="examples/report_page_1.png" width="32%">
  <img alt="Example report, executive summary and risk overview" src="examples/report_page_2.png" width="32%">
  <img alt="Example report, technical findings" src="examples/report_page_3.png" width="32%">
</p>

<sub>The published copy has its document properties cleaned, so its bytes differ from the signed original. The checks below were run on the original.</sub>

Checking that same report offline, then rebuilding it from its evidence (real output from the lab assessment, shortened):

```text
$ zerosixteen verify rpt_d7ada55c5499.pdf
OK rpt_d7ada55c5499.pdf signed by 2d9c27c31bd9e5da (pinned key)

$ zerosixteen replay rpt_d7ada55c5499
MATCH report rpt_d7ada55c5499 (pdf) from 5 evidence item(s)
recorded  db341dde013e964fb7a723113e22b77effe3bc62c966b661f3903e9bbee651a4
replayed  db341dde013e964fb7a723113e22b77effe3bc62c966b661f3903e9bbee651a4
```

## Screenshots

| Light | Dark |
|:---:|:---:|
| <img alt="Overview, light" src="docs/screenshots/overview_light.png"> | <img alt="Overview, dark" src="docs/screenshots/overview_dark.png"> |
| <img alt="Findings split by triage state, light" src="docs/screenshots/findings_light.png"> | <img alt="Findings split by triage state, dark" src="docs/screenshots/findings_dark.png"> |
| <img alt="History comparing two collections, light" src="docs/screenshots/history_light.png"> | <img alt="A finding with its evidence and triage panel, dark" src="docs/screenshots/finding_dark.png"> |
| <img alt="Overview with the sidebar collapsed, light" src="docs/screenshots/overview_collapsed_light.png"> | <img alt="Signed reports and the report generator, dark" src="docs/screenshots/reports_dark.png"> |
| <img alt="Overview with the open findings shown as a donut, light" src="docs/screenshots/overview_donut_light.png"> | <img alt="Overview with the open findings shown as a donut, dark" src="docs/screenshots/overview_donut_dark.png"> |

<p align="center">
  <img alt="The open findings card in its bar and donut views, light and dark: the same severity counts with one legend" src="docs/screenshots/open_findings_bar_donut.png" width="100%">
</p>

<sub>The open findings card in its two views, Bar (the default) and Donut, in light and dark. Both show the same counts.</sub>

<p align="center">
  <img alt="Overview on a phone, light" src="docs/screenshots/mobile_light.png" width="30%">
  &nbsp;&nbsp;
  <img alt="Findings on a phone, dark" src="docs/screenshots/mobile_dark.png" width="30%">
</p>

## Status and validation

ZeroSixteen is at **version 1.1** and in active development. It is a working tool for one operator on one machine, **not yet a production product**.

**Tested so far**

* An automated suite of 731 tests, run on Python 3.11, 3.12 and 3.13, covering collection, scope enforcement, the evidence chain, signing, replay (including reports made by an earlier build), triage, history, archiving, every export format and the dashboard.
* Hostile input tests: malformed and oversized files, injection attempts in banners and pages, forged requests to the dashboard.
* The dashboard in both themes on desktop and phone sizes, keyboard use and use without JavaScript, in Chrome.

**Not yet validated**

* Use on a real client engagement.
* An independent human security audit or penetration test of ZeroSixteen itself.
* Use by teams: there is no login, so the dashboard only listens on the local machine.
* Vulnerability knowledge: version strings are not yet matched against CVE data.

## Built with AI assistance

ZeroSixteen is Daniel Issaq's product. He defined what it does, its security model and its design, and decides what ships. It was built with Claude, Anthropic's AI coding assistant, as the main implementation tool, with automated tests and AI assisted security and design reviews along the way.

## Responsible use

ZeroSixteen is for systems you own or are authorized in writing to assess. It refuses public internet ranges unless that is explicitly enabled, and it does not exploit, guess credentials or hide its traffic.

## Access

The source code is private. For a demonstration, collaboration or access, contact [@danielissaq](https://github.com/danielissaq) on GitHub.

---

<sub>© 2026 Daniel Issaq. All rights reserved. ZeroSixteen is proprietary software. This repository contains documentation, screenshots and an example report only; no source code, and no right to use, copy or redistribute ZeroSixteen is granted. See [LICENSE](LICENSE).</sub>
