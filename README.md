# Emerson Westview Financial

**Status:** Pre-launch (Phase 0 — Documentation & Configuration)  
**Team:** You + Akra (Tyrel & Joseph)  
**Last Updated:** November 2025

---

## What Is This?

Emerson Westview is a **modular financial research and alert system** that transforms:

- **Screeners** (distressed credit, banking plumbing, industrial policy, quality equity)
- **Triggers** (technical, fundamental, event-driven, macro)
- **Positions** (tracked live with conviction levels and inverse thesis)
- **Events** (logged trigger fires with full context)
- **Journal** (decision audit trail with outcome learning)

...into a **live dashboard** with decision support and learning feedback loops.

**In one sentence:** A transparent, auditable research system that routes alerts to your positions, logs your decisions, and grows smarter from each trade.

---

## Quick Start

1. **New to the system?** Start here: [`docs/EW_01_Start_Here_Brief.docx`](docs/EW_01_Start_Here_Brief.docx)
   - Explains the vision, 4 modules, and commercial approach

2. **Need to set up the infrastructure?** See [`configuration/README.md`](configuration/README.md)
   - API keys, database setup, n8n workflows, secrets management

3. **Want to understand the architecture?** See [`docs/EW_02_Technical_Architecture.docx`](docs/EW_02_Technical_Architecture.docx)
   - Data flows, module relationships, infrastructure diagram

4. **Building the database?** See [`docs/EW_03_Database_Schema.docx`](docs/EW_03_Database_Schema.docx)
   - Full schema: positions, triggers, events, journal_entries

---

## Repository Structure

```
emerson-westview/
├── README.md                              ← You are here
├── .gitignore                             ← Secrets, node_modules, logs
├── LICENSE                                ← MIT
│
├── docs/
│   ├── EW_01_Start_Here_Brief.docx        Vision & approach for Akra
│   ├── EW_02_Technical_Architecture.docx  Data flows & infrastructure
│   ├── EW_03_Database_Schema.docx         Postgres schema definition
│   ├── EW_04_Trigger_Taxonomy.docx        Trigger types & categories
│   ├── EW_05_Council_Governance.docx      Personas & debate engine
│   └── EW_06_Case_Studies.docx            TGT, DEO, DXY examples
│
└── configuration/
    ├── README.md                          ← DETAILED SETUP GUIDE
    ├── .env.example                       ← Secrets template
    │
    ├── schema/
    │   ├── 001_init.sql                   Create base tables
    │   ├── 002_seed_triggers.sql          Insert trigger definitions
    │   └── 003_indexes.sql                Performance indexes
    │
    ├── workflows/
    │   ├── 1_tradingview_ingestion.json   TradingView → DB → Notification
    │   ├── 2_fred_daily_snapshot.json     Macro data pull
    │   ├── 3_gmail_rss_parser.json        Policy feed parsing
    │   ├── 4_trigger_evaluator.json       Daily trigger check
    │   └── deployment_guide.md            How to import workflows
    │
    ├── tradingview_alerts.json            Alert definitions
    ├── fred_series.json                   Macro series list
    ├── rss_feeds.json                     Policy feed URLs
    └── TROUBLESHOOTING.md                 Common issues & fixes
```

---

## The Four Modules

Each module is a **separate research domain** that flows into the same database:

| Module | Purpose | Data Sources | Triggers |
|--------|---------|--------------|----------|
| **Module 1: Distressed Credit** | REIT/bond screening, credit fragility | SEC filings, FINRA, spreads | Downgrades, price moves, covenant stress |
| **Module 2: Banking Plumbing** | Liquidity & stress detection | FRED (RRP, TGA), Fed data | Stress spikes, regime shifts |
| **Module 3: Industrial Policy** | Government catalysts, supply chains | Congress.gov, Energy.gov, Defense.gov | Policy changes, funding announcements |
| **Module 4: Quality Equity** | Long convictions, chart-driven entry/exit | TradingView, fundamentals | RSI oversold, price breaks, earnings |

All four modules write to the same 4 Postgres tables. All signals synthesize at dashboard level.

---

## Core Architecture (One Diagram)

```
DATA SOURCES (External)
├── TradingView    (Technical alerts)
├── FRED API       (Macro snapshots)
└── Gmail/RSS      (Policy events)
        ↓
n8n WORKFLOWS (Signal Processing)
├── Ingest alert → Lookup position/trigger → Evaluate → Fire event
├── Pull FRED → Compare baseline → Calculate regime → Store snapshot
└── Parse Gmail → Extract keywords → Link to positions → Create event
        ↓
POSTGRES (Persistent Memory)
├── positions      (What you own)
├── triggers       (The rules)
├── events         (What happened)
└── journal_entries (What you learned)
        ↓
DASHBOARD (The View)
├── Position Summary
├── Event Log
├── Journal Inbox (waiting for you)
├── Regime Context
└── Inverse Thesis Tracker
        ↓
YOU (Make decisions, learn, improve)
```

---

## Phase 0 Checklist (Getting Live)

- [ ] Postgres schema deployed
- [ ] n8n instance configured with API credentials
- [ ] TradingView webhook connected and tested
- [ ] FRED API key verified
- [ ] Gmail service account set up
- [ ] All workflows imported to n8n
- [ ] Sample position + trigger created
- [ ] End-to-end test: Fire TradingView alert → See it in DB → See notification
- [ ] GitHub repo structure clean and documented
- [ ] Akra handoff meeting scheduled

---

## Key Concepts

### Separation of Concerns (Why 4 Tables?)

- **`positions`** — What you own. Persistent. Reusable across triggers.
- **`triggers`** — The rules. Reusable across positions. Can be tweaked without affecting past events.
- **`events`** — Audit trail. Every time a trigger fired, with full context and timestamp.
- **`journal_entries`** — Your decisions & reflections. Where you learn from outcomes.

**Example:** You own DEO and set up a "RSI < 30" trigger. Six months later, you add TGT to the same trigger. The trigger row doesn't change. Two new position-trigger combinations. One rule fires for both when conditions hit.

### Event-Driven, Not Time-Driven

You don't check dashboards constantly. **Events come to you** with full context:
- Which position?
- Which trigger rule?
- What's the regime (calm or stressed)?
- What's the inverse thesis (kill conditions)?
- Pre-filled journal stub ready for your decision

### Learning System

Each journal entry is a data point. Over time, you build a regret database:
- Which triggers are noisy?
- Which macro conditions matter?
- How early/late are my signals?
- What patterns keep repeating?

---

## For Akra: What We Need From You

1. **Clean data pipes** — Reliable connections from TradingView, FRED, Gmail
2. **Trigger deployment** — Wire up the 4 core workflows in n8n
3. **Dashboard integration** — Connect Postgres to Google Sheets + EmersonWestview GPT
4. **Operational handoff** — Document state machine, kill switches, audit procedures

This is **not** "build us a predictor." It's **"operationalize our judgment, automate the plumbing, and make learning systematic."**

---

## Documentation

All deep dives are in the `docs/` folder:

- **EW_01** — Vision (read first)
- **EW_02** — Architecture & infrastructure
- **EW_03** — Database schema (technical)
- **EW_04** — Trigger taxonomy (definitions of all alert types)
- **EW_05** — Governance & personas (how the system makes decisions)
- **EW_06** — Case studies (three worked examples: TGT, DEO, DXY)

---

## Setup Instructions

**Detailed setup guide:** See [`configuration/README.md`](configuration/README.md)

TL;DR:
1. Install Postgres, n8n
2. Generate API keys (TradingView, FRED, Gmail)
3. Deploy schema (`001_init.sql` → `002_seed_triggers.sql` → `003_indexes.sql`)
4. Import workflows to n8n (4 JSON files)
5. Map credentials
6. Test end-to-end
7. Launch

---

## License

MIT License — See LICENSE file

---

## Questions?

For setup issues, see `configuration/TROUBLESHOOTING.md`

For architecture questions, see the docs folder (start with EW_02).

For Akra team: Contact rmichaelbell@outlook.com for implementation details.
