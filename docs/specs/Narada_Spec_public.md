# Narada — Public Spec

# NARADA
## 1. Vision & North Star

Narada is a real-time prediction engine that fuses open-source intelligence signals with an adversarial 4-LLM debate protocol to produce calibrated probability estimates on world events — then bets those estimates against Polymarket when edge exists.

The product has two layers that reinforce each other:

- A **world intelligence monitor** (forked from WorldMonitor, MIT licensed) that surfaces real-time geopolitical, military, economic, and infrastructure signals on an interactive global map.
- A **prediction engine tab** that transforms signal convergence into probability estimates, tracks resolution, and over time powers an automated Polymarket betting bot.

> **THE CORE INSIGHT**
>
> Grok's February 28 Iran strike prediction wasn't magic — it was pattern recognition across open data: Geneva talks collapsed, Trump signaled a 10-15 day decision window, US/Israeli assets were positioned in the Gulf, satellite signals showed a narrow preemptive window. Narada systematizes this process across 4 LLMs, scores its own predictions, and bets when the market is behind.

### 1.1 What Makes This Different

| | Existing Tools | WorldMonitor | Narada |
|---|---|---|---|
| **Cost** | Expensive OSINT platforms ($$$) | Free, open source, real-time signals | Inherits WorldMonitor signals + adds prediction layer |
| **AI** | Single LLM summaries | Groq Llama 3.1 8B only | 4-LLM adversarial debate (Gemini, GPT-4o, Claude, Grok) |
| **Prediction** | No prediction layer | Monitoring only, no forecasts | Probability estimates with calibration tracking |
| **Track record** | No track record | No resolution scoring | Brier score logged on every prediction |
| **Monetization** | No monetization path | No monetization path | Polymarket bot: edge × Kelly criterion = alpha |

---

## 2. Product Overview

### 2.1 Domain Scope

Narada covers three prediction domains, each with distinct signal structures and timescales:

| Domain | Signal Lead Time | Data Velocity | Example Predictions |
|---|---|---|---|
| Political / Geopolitical | Days to weeks | Medium | Military strikes, regime changes, sanctions, coups |
| Economic | Hours to days | High | Recession timing, rate decisions, commodity shocks |
| Scientific | Weeks to months | Low | Trial results, breakthrough announcements, agency approvals |

### 2.2 The Two-Tab Product

The UI is a single application with two primary tabs. WorldMonitor is the signal layer. Narada is the prediction layer. They share the same underlying data.

| Monitor Tab (WorldMonitor) | Predictions Tab (Narada) |
|---|---|
| Interactive global map with 25 data layers | Active prediction cards with live probability |
| Real-time news feed, 100+ RSS sources | LLM debate transcripts per prediction |
| Country Instability Index (CII) scores | Resolved predictions with Brier scores |
| Geographic convergence alerts | Per-LLM accuracy leaderboard by domain |
| Military asset tracking (ADS-B, AIS) | Polymarket market matching + edge signals |
| Polymarket as a leading indicator | Bet queue with Kelly-sized recommendations |

---

## 3. System Architecture

Narada is built in four distinct layers. WorldMonitor provides layers 1 and 2. Narada builds layers 3 and 4 on top.

> **ARCHITECTURE PRINCIPLE**
>
> WorldMonitor is the radar screen. Narada is the targeting system. Never conflate the two — keep them decoupled so each can evolve independently.

### 3.1 Layer Overview

| # | Layer | What It Does | Source |
|---|---|---|---|
| 1 | Signal Ingest | RSS feeds, ADS-B flights, AIS vessels, GDELT, ACLED, NASA FIRMS, Polymarket | WorldMonitor (keep) |
| 2 | Signal Processing | CII scoring, Welford anomaly detection, geographic convergence, threat classification | WorldMonitor (keep) |
| 3 | Prediction Engine | Trigger logic, 4-LLM debate protocol, probability synthesis, calibration logging | Narada (build new) |
| 4 | Market Layer | Polymarket market matching, edge calculation, Kelly bet sizing, execution queue | Narada (build new) |

### 3.2 Data Flow

1. WorldMonitor ingests 100+ RSS feeds, ADS-B military flight data via OpenSky, AIS naval vessel data, GDELT/ACLED protest and conflict events, NASA FIRMS satellite fire detection, and Polymarket market prices on a continuous polling cycle.

2. The Signal Processing layer runs Welford's online algorithm per event type/region/weekday to detect anomalies (z-score thresholds: 1.5 low, 2.0 medium, 3.0+ high). Geographic convergence detection bins events into 1°×1° cells and fires alerts when 3+ signal types co-occur within 24 hours. CII scores update in real time.

3. The Prediction Trigger Engine monitors processed signal outputs. When trigger thresholds are met, it assembles a structured Signal Brief and initiates a 4-LLM debate.

4. The 4-LLM Debate Protocol runs three rounds: independent estimation, cross-examination, and forced dissent. Outputs are synthesized into a probability estimate with a minority report.

5. The Prediction Card is created, stored in Supabase, and displayed in the Narada tab.

6. The Market Matcher queries Polymarket's API, semantically matches open markets to the prediction, and computes edge (Narada P vs market P).

7. If edge exceeds threshold, a bet recommendation is generated using Kelly Criterion sizing and added to the Bet Queue.

8. On event resolution, the outcome is logged, a Brier score is computed, and calibration weights are updated.

---

## 4. Prediction Engine

### 4.1 Trigger Logic

The engine opens a new prediction debate when any of the following trigger conditions are met. Triggers are evaluated every 5 minutes against the WorldMonitor signal output stream.

| Trigger Condition | Threshold | Notes |
|---|---|---|
| CII spike for a country | +15 points in 24h | Absolute jump, not percentage. Normalize against baseline floors (Ukraine ≥55, Syria ≥50). |
| Geographic convergence alert | 3+ signal types in same 1°×1° cell | WorldMonitor convergence detection feeds this directly. |
| Polymarket market price move | >10% shift in under 1 hour | Market moving before news = early signal. Flag and open debate. |
| Military asset surge | z-score ≥ 3.0 for theater | Uses WorldMonitor's Welford baseline. 5 operational theaters defined. |
| Anomaly z-score composite | Weighted composite ≥ 2.5 | Multiple mild anomalies across signal types summing to a meaningful composite. |
| Manual trigger | Analyst-initiated | Dashboard button opens debate on any topic with manual signal brief input. |

> **DEDUPLICATION**
>
> Apply a 48-hour cooldown per country/event-type pair after a trigger fires to prevent debate storms during ongoing crises. Ongoing active predictions for a country suppress new triggers for the same domain unless CII moves another 20+ points.

### 4.2 The Signal Brief

Before initiating the 4-LLM debate, the engine assembles a structured Signal Brief. This is the shared context all four LLMs receive. It must be deterministic — every LLM gets exactly the same brief.

```typescript
interface SignalBrief {
  trigger: {
    type: "cii_spike" | "convergence" | "polymarket" | "surge" | "manual";
    fired_at: ISO8601;
    description: string;
  };
  subject: {
    country: string;     // ISO 3166-1 alpha-2
    region: string;
    domain: "geopolitical" | "economic" | "scientific";
  };
  signals: {
    cii_current: number;          // 0-100
    cii_24h_delta: number;
    cii_7d_trend: number[];
    convergence_alerts: ConvergenceAlert[];
    military_anomalies: AnomalyRecord[];
    polymarket_relevant: MarketSnapshot[];
    news_headlines: NewsItem[];   // top 10, tiered by source
    acled_events_7d: number;
    active_military_assets: AssetSummary;
  };
  base_rate: {
    event_type: string;
    historical_frequency: number | null;
    source: string;
  };
  context_window_days: number;   // prediction resolution window

  // v1.1: Howell risk typology — auto-classified by GPT-4o
  risk_classification: {
    primary_category: string;    // CivilUnrest | GovtInstability | Corruption |
                                 // PolicyUncertainty | LegalRegulatoryRisk |
                                 // Terrorism | Expropriation
    secondary_category: string | null;
    classification_confidence: number; // 0.0-1.0
  };

  // v1.1: WGI + ICRG structural context anchors
  structural_baseline: {
    wgi_composite: number | null;   // World Bank WGI score (-2.5 to +2.5)
    wgi_year: number | null;
    icrg_composite: number | null;  // ICRG Political Risk Rating (0-100)
    icrg_month: string | null;      // YYYY-MM
  };
}
```

> **v1.1 ADDITION — HOWELL RISK TYPOLOGY**
>
> GPT-4o automatically classifies every prediction into a standardized risk category during Signal Brief assembly. This costs one extra API call and adds one field to the schema — but makes Narada's outputs actionable for enterprise risk teams, not just Polymarket traders.

### 4.3 Structural Baseline Integration (v1.1)

Two institutional data sources are fetched during Signal Brief assembly and included as structural context. These are not real-time validation — they are long-run anchors that prevent Narada from over-reacting to short-term noise in countries with fundamentally stable governance.

| Source | Update Frequency | Field | Use in Narada |
|---|---|---|---|
| World Bank WGI | Annual | wgi_composite (-2.5 to +2.5) | Included in signal_brief.structural_baseline. Low WGI scores amplify CII trigger sensitivity — unstable states need lower CII thresholds to fire debates. |
| ICRG Political Risk | Monthly | icrg_composite (0-100) | Included in signal_brief.structural_baseline. Provides a 12-month trend baseline. A country with steadily declining ICRG score over 6 months is structurally different from one with a single-month CII spike. |

> **IMPORTANT FRAMING**
>
> WGI updates annually. ICRG updates monthly. Neither can validate a 7-day prediction. Their role is structural context in the Signal Brief, not post-hoc validation. Do not compare Narada's real-time probability outputs against these indices as if they are comparable signals.

### 4.4 The 4-LLM Debate Protocol

The debate runs three sequential rounds. Each LLM is assigned a domain-specific role that leverages its known strengths.

#### Round 1 — Independent Estimation

All four LLMs receive the Signal Brief simultaneously. Each returns independently with no knowledge of the others' outputs:

- `probability`: float 0.0–1.0
- `confidence`: "low" | "medium" | "high"
- `reasoning`: string (max 300 words)
- `key_signals_used`: string[] — which signals drove the estimate
- `key_signals_ignored`: string[] — which signals were discounted and why
- `resolution_criteria`: string — how this prediction should be scored as true/false

#### Round 2 — Cross-Examination

Each LLM receives the Signal Brief plus all four Round 1 outputs. Each LLM may now:

- Revise their probability estimate (up or down)
- Rebut a specific other LLM's reasoning (must cite which LLM and which claim)
- Identify signals the group collectively missed
- Flag if consensus feels dangerously comfortable (groupthink warning)

#### Round 3 — Forced Dissent (Claude Only)

Claude receives all Round 1 and Round 2 outputs and is instructed to produce the strongest possible counterargument to the emerging consensus, regardless of whether Claude privately agrees. This surfaces the minority report that becomes a required field on every prediction card.

**Prompt for Round 3 (Claude):**

```
"You are a professional devil's advocate. The group currently leans toward [X]% probability
of [event]. Construct the most compelling argument for why this estimate is WRONG.
Identify: (1) what the group is overweighting, (2) historical precedents being ignored,
(3) what the actor's actual incentive structure suggests. Do not hedge. Make the strongest case."
```

#### Synthesis

After Round 2, a weighted average is computed. Weights are initialized equally (25% each) and updated over time based on per-LLM Brier scores per domain:

```
final_probability = Σ (llm_weight[i] × llm_round2_probability[i])
                    for i in {Gemini, GPT-4o, Claude, Grok}
```

If any two LLMs' Round 2 estimates differ by more than 25 percentage points, the prediction card is flagged as **HIGH DISAGREEMENT** and displayed with a warning banner. Do not suppress — high disagreement is informative, and triggers mandatory HITL review before any bet executes (see Section 8.5).

---

## 5. LLM Role Assignments

Each LLM has a primary role that reflects its known strengths. These roles are used to craft domain-specific system prompts.

| LLM | Primary Role | Geopolitical | Economic / Scientific |
|---|---|---|---|
| **Grok** | Real-time OSINT | X/Twitter signal detection, breaking OSINT, asset positioning data | Market sentiment, Fed leak detection, researcher discourse |
| **Gemini** | Signal Synthesis | Cross-referencing diplomatic statements, satellite reporting, broad corpus | Earnings data, macro report synthesis, preprint monitoring |
| **GPT-4o** | Structured Reasoning | Scenario trees, formal probability estimation, chain-of-thought | Quantitative reasoning, indicator correlation, statistical interpretation |
| **Claude** | Designated Skeptic | Historical pattern matching, steelmanning, forced dissent in Round 3 | Literature synthesis, methodology critique, replication risk, contrarian read |

> **THE CONSENSUS TRAP**
>
> All four LLMs are trained on correlated data. They will agree on obvious things and all be wrong together on tail events. Claude's forced-dissent role in Round 3 is the primary defense against groupthink. Never remove this pass — even when Claude's dissent turns out to be wrong, it surfaces the best counterargument for the analyst to evaluate.

---

## 6. Prediction Card Schema

### 6.1 Database Schema (Supabase)

**Table: `predictions`**

```sql
CREATE TABLE predictions (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  domain            TEXT NOT NULL CHECK (domain IN ('geopolitical', 'economic', 'scientific')),
  event_description TEXT NOT NULL,
  resolution_criteria TEXT NOT NULL,
  subject_country   TEXT,          -- ISO 3166-1 alpha-2
  subject_region    TEXT,
  trigger_type      TEXT NOT NULL,
  trigger_detail    JSONB,
  signal_brief      JSONB NOT NULL, -- full SignalBrief snapshot
  window_start      TIMESTAMPTZ NOT NULL,
  window_end        TIMESTAMPTZ NOT NULL,
  llm_votes         JSONB NOT NULL, -- {gemini, gpt4o, claude, grok}: {r1, r2}
  debate_transcript JSONB NOT NULL,
  minority_report   TEXT NOT NULL,  -- Claude Round 3 output
  high_disagreement BOOLEAN DEFAULT false,
  probability       NUMERIC(5,4) NOT NULL,
  confidence        TEXT CHECK (confidence IN ('low', 'medium', 'high')),
  polymarket_market_id          TEXT,
  polymarket_price_at_creation  NUMERIC(5,4),
  edge_at_creation              NUMERIC(5,4),
  status            TEXT DEFAULT 'active' CHECK (status IN ('active', 'resolved', 'voided')),
  resolved_at       TIMESTAMPTZ,
  resolution_outcome BOOLEAN,
  -- v1.1 additions
  risk_primary_category         TEXT,         -- Howell typology primary class
  risk_secondary_category       TEXT,         -- Howell typology secondary class
  risk_classification_confidence NUMERIC(3,2),
  wgi_composite                 NUMERIC(5,3), -- World Bank WGI at prediction time
  icrg_composite                NUMERIC(5,2), -- ICRG Political Risk Rating
  hitl_required                 BOOLEAN DEFAULT false,
  hitl_reviewed_by              TEXT,
  hitl_reviewed_at              TIMESTAMPTZ,
  brier_score       NUMERIC(5,4),
  probability_history JSONB DEFAULT '[]'      -- [{ts, p, reason}]
);
```

**Table: `llm_calibration`**

```sql
CREATE TABLE llm_calibration (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  llm            TEXT NOT NULL CHECK (llm IN ('gemini', 'gpt4o', 'claude', 'grok')),
  domain         TEXT NOT NULL,
  prediction_id  UUID REFERENCES predictions(id),
  r1_probability NUMERIC(5,4),
  r2_probability NUMERIC(5,4),
  r2_brier_score NUMERIC(5,4),
  created_at     TIMESTAMPTZ DEFAULT now()
);
```

### 6.2 UI Card Display Elements

| UI Element | Data Source & Notes |
|---|---|
| Status badge | ACTIVE / RESOLVED / VOIDED with color coding. High disagreement adds a warning banner. |
| Domain + opened date | e.g. "Geopolitical · Opened Feb 28" |
| Event description | Plain language event. Pulled from `event_description` field. |
| Probability bar | Visual progress bar + percentage. Color: green <30%, yellow 30–60%, red >60%. |
| Resolution window | `window_start` to `window_end` displayed as "Mar 1 – Mar 7" |
| Signal fingerprint | Top 4 signals that drove the trigger, displayed as compact pills. |
| LLM vote strip | 4 mini-bars, one per LLM, showing Round 2 estimate. Consensus line overlay. |
| Minority report | Claude's Round 3 dissent, truncated to 2 lines with expand. Always shown. |
| Risk category badge | **v1.1**: Howell typology label shown under domain. e.g. "Civil Unrest" or "Policy Uncertainty". |
| Structural baseline | **v1.1**: WGI composite + ICRG score shown as small context strip. |
| HITL review banner | **v1.1**: HIGH DISAGREEMENT cards show "Pending Expert Review" and are locked from bet execution. |
| Polymarket edge | Shows "Market: 58% · Narada: 74% · Edge: +16%" only if market match exists. |
| Action buttons | [View Full Debate] [Signal Map] [Share] [Bet Recommendation (if edge exists)] |

---

## 7. Calibration Engine

The calibration engine is the most important component in the system. Without it, Narada is just opinions with a UI. With it, Narada has a track record — the only defensible moat in the prediction business.

> **NON-NEGOTIABLE**
>
> Every prediction must be scored on resolution. A prediction engine without calibration is a vibes machine. Never ship a bet recommendation until at least 50 resolved predictions have established whether Narada's edge is real.

### 7.1 Brier Score

On resolution, the Brier score is computed and stored. Lower is better. A perfect forecaster scores 0. A coin flip scores 0.25.

```
brier_score = (probability - outcome)²

// outcome: 1.0 if event occurred, 0.0 if it did not
// Example: predicted 0.74, event occurred    → brier = (0.74 - 1.0)² = 0.0676
// Example: predicted 0.74, event did NOT occur → brier = (0.74 - 0.0)² = 0.5476
```

### 7.2 Dynamic Weight Adjustment

LLM weights start equal (0.25 each) and update after every 10 resolved predictions per domain using a rolling 30-prediction window:

```
rolling_brier[llm][domain] = avg(last 30 brier scores for llm in domain)
inverse_brier[llm]         = 1 / (rolling_brier[llm] + 0.001)
weight[llm]                = inverse_brier[llm] / Σ(inverse_brier)

// Minimum weight floor: 0.10 — no LLM gets less than 10% weight
```

### 7.3 Resolution Protocol

- Event occurs within window → `outcome = true`
- Window expires without event → `outcome = false`
- Resolution criteria ambiguous or partially correct → `status = voided`, excluded from calibration
- Void rate above 10% = poor resolution criteria design — review and tighten

---

## 9. Tech Stack & Infrastructure

### 9.1 Inherited from WorldMonitor (keep unchanged)

| Component | Technology | Notes |
|---|---|---|
| Frontend | TypeScript, Vite, deck.gl (WebGL), MapLibre GL | Keep as-is. Narada adds a tab, not a new app. |
| Edge Functions | Vercel Edge Functions (30+ existing) | Pattern to follow for Narada's new edge functions. |
| Caching | Redis via Upstash | Extend with Narada's own cache namespaces. |
| Signal Ingestion | 100+ RSS, OpenSky, VesselFinder, GDELT, ACLED, NASA FIRMS | Narada consumes outputs, does not touch ingest code. |
| Anomaly Detection | Welford's online algorithm in Redis | Narada's trigger engine reads z-score outputs directly. |

### 9.2 New Narada Components

| Component | Technology | Notes |
|---|---|---|
| Database | Supabase (PostgreSQL) | `predictions`, `llm_calibration`, `bet_queue`, `market_matches` tables. |
| LLM APIs | Gemini API, OpenAI API, Anthropic API, xAI Grok API | Called independently per debate round. Parallel in R1, sequential in R2/R3. |
| Debate Orchestrator | Vercel Edge Function (new) | `/api/oracle/debate` — manages 3-round protocol, assembles synthesis. |
| Market Matcher | Vercel Edge Function (new) | `/api/oracle/market-match` — Polymarket query + GPT-4o semantic matching. |
| Trigger Engine | Vercel Cron (every 5 min) | `/api/oracle/trigger-check` — reads WorldMonitor signal outputs, evaluates triggers. |
| Calibration Engine | Supabase Edge Function | Fires on prediction resolution. Updates Brier scores and LLM weights. |
| Bet Queue | Supabase table + UI | Phase 1: notifications. Phase 2: one-click execute. Phase 3: auto-execute. |
| Notifications | Telegram Bot API | Edge + bet alerts delivered to private Telegram channel. |

### 9.3 API Keys Required

- `ANTHROPIC_API_KEY` — Claude debate + Round 3 dissent
- `OPENAI_API_KEY` — GPT-4o structured reasoning + market matching
- `GOOGLE_AI_API_KEY` — Gemini signal synthesis
- `XAI_API_KEY` — Grok real-time OSINT
- `SUPABASE_URL` + `SUPABASE_ANON_KEY` + `SUPABASE_SERVICE_KEY`
- `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` — bet alert notifications
- All WorldMonitor keys: `GROQ`, `UPSTASH`, `OPENSKY`, `VESSELFINDER`, `NASA_FIRMS`, etc.

---

## 11. Risks & Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| LLM groupthink on correlated training data | **HIGH** | Claude Round 3 forced dissent is non-negotiable. If >80% consensus on all predictions, the dissent prompt needs strengthening. |
| Model overconfidence on sensitive geopolitical events | **HIGH** | GPT-4o and Claude systematically underestimate tail probabilities. Track calibration by event type and apply bias-correction nudges per model per domain. |
| Thin calibration data leading to false edge signals | **HIGH** | Mandatory 50 resolved predictions before Phase 2. Display a calibration counter in the Narada tab. No exceptions. |
| WorldMonitor codebase complexity (699 commits) | **MEDIUM** | Spend full Day 1 reading `src/` structure before touching anything. Build Narada as a decoupled layer — never modify core WorldMonitor signal processing. |
| Polymarket resolution ambiguity | **MEDIUM** | Set explicit `resolution_criteria` at prediction creation, not after. Ambiguous resolutions voided. Void rate >10% = red flag. |
| LLM API rate limits during debate bursts | **MEDIUM** | Implement per-LLM circuit breakers. If one LLM unavailable, run 3-LLM debate and flag the gap in the card. |
| Vercel Edge Function timeout on 3-round debate | **LOW** | R1 (parallel) + R2 (parallel) + R3 (single) must complete within 30s. Use streaming. If needed, split into chained function calls. |
| Kelly criterion on miscalibrated model | **HIGH** | Mandatory 0.25× fractional Kelly in Phase 2. Hard cap 5% bankroll per bet, 20% daily exposure. Non-adjustable without calibration review. |
| WGI/ICRG data staleness misused as real-time signal | **MEDIUM** | **(v1.1)** These are structural context only. Annual/monthly cadence means they cannot validate 7-day predictions. Framed clearly in Signal Brief as baseline anchors, not live indicators. |
| RoBERTa/BERTopic infrastructure complexity in Phase 4 | **MEDIUM** | **(v1.1)** Do not deploy NLP models inside Vercel Edge Functions — Python runtime incompatibility. Use dedicated FastAPI microservice or Hugging Face Inference API. Keep decoupled from core Narada pipeline. |
| HITL review bottleneck on high-disagreement markets | **LOW** | **(v1.1)** If analyst unavailable, HIGH DISAGREEMENT bets queue in `hitl_hold` indefinitely. Implement 24h expiry on `hitl_hold` entries — stale opportunities are better missed than executed without review. |

---

## 12. Success Metrics

### 12.1 Prediction Quality

| Metric | Target | Notes |
|---|---|---|
| Average Brier score | < 0.20 | Benchmark: coin flip = 0.25, expert forecaster ~0.15. Track from prediction #1. |
| Calibration accuracy | Within ±10% per bucket | Events predicted at 70% should occur ~70% of the time. Build a calibration chart. |
| Resolution void rate | < 10% | High void rate = poor resolution criteria. Review and tighten the criteria prompt. |
| Debate disagreement rate | > 20% of predictions | If LLMs agree >80% of the time, the Round 3 dissent prompt is not working. |

## Public Notes

- This public spec is an **alerts-only** framework. It does not include automated trading or execution logic.
- All API access is **bring-your-own-keys**. No keys are shipped or stored in this repo.
- Model prompts and operational policies may differ from internal deployments.
