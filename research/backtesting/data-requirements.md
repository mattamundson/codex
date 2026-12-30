# Market Data Requirements — ES Futures, SPY, SPY Options

Status: draft for review
Scope: initial universe is ES futures, SPY shares, and SPY equity options, intraday horizons
measured in minutes to hours (not sub-second).
Purpose: define the data standard a production-grade backtesting and validation system must meet,
so that platform selection follows from the requirement rather than the reverse.

## 0. Framing

Four layers of data, each answering a different question:

| Layer            | Question it answers                                                        |
| ---------------- | -------------------------------------------------------------------------- |
| Market truth     | What prices, quotes, and liquidity actually existed at instant `t`?         |
| Reference truth  | What instruments existed at instant `t`, with what terms?                   |
| Execution truth  | What could we realistically have transacted at, net of all costs?           |
| Research truth   | What did we actually try, and what did live execution actually deliver?     |

Most retail backtests get layer 1 approximately right and ignore layers 2, 3, and 4 entirely. The
fourth layer is the one that is almost always missing and is the cheapest to build.

The governing test for the whole system:

> Can the system reproduce exactly which instruments existed, exactly what the bid and ask were,
> exactly what information the strategy could have known at that instant, and realistically
> determine whether the trade could have been filled?

No dataset makes a strategy profitable. The purpose of this standard is narrower and achievable:
to make the *verdict* on a strategy trustworthy, and in particular to make a negative verdict
trustworthy so that capital is not committed to noise.

---

## 1. Timestamps — the requirement that subsumes most others

This belongs first because getting it wrong invalidates everything downstream, and because it is
routinely omitted from data specifications.

Every raw event record used in high-fidelity validation must carry, at minimum:

| Field       | Meaning                                                | Requirement            |
| ----------- | ------------------------------------------------------ | ---------------------- |
| `ts_event`  | Exchange matching-engine timestamp                      | Required, nanoseconds  |
| `ts_recv`   | Timestamp the data was received at the capture point    | Required, nanoseconds  |
| `ts_in_delta` | Capture-to-publication delta, where the vendor exposes it | Recommended         |
| `sequence`  | Feed sequence number                                    | Required for ordering  |

**The rule: strategies consume `ts_recv`, never `ts_event`.** A receive timestamp is at the
vendor capture point, not automatically the strategy's arrival time; include the applicable data
delivery and decision latency before simulating action. Stage 1 minute aggregates are a separate,
screening-only capability tier: use the completed bar's known availability time or a documented
conservative availability delay, and never claim raw-event timing or sequence validation from bars.

A backtest that reacts to an event at its exchange timestamp has granted itself zero-latency
telepathy. The gap between `ts_event` and `ts_recv` is real and is not constant — it widens exactly
during the fast markets where most breakout and momentum signals fire. Backtesting on `ts_event`
systematically overstates performance in precisely the conditions the strategy depends on.

### 1.1 The cross-venue latency budget

ES matches at CME in Aurora, Illinois. SPY and SPY options match in the New Jersey venues. These are
roughly 4 ms apart one way at the speed of light in fibre, and materially more over ordinary
infrastructure.

Any strategy that observes an ES event and acts in SPY or SPY options — or vice versa — must have an
explicit, configured latency budget applied between observation and action. This is not a refinement
to add later. A cross-market signal backtested with a shared clock and no latency term is not a
pessimistic estimate of a real strategy; it is a different strategy that cannot be traded.

Required configuration, versioned with the strategy:

```
market_data_delivery_ms  # vendor capture to strategy availability
decision_latency_ms      # signal computation
order_transit_ms         # our infrastructure to broker
broker_to_venue_ms       # broker routing
cross_venue_ms           # CME <-> NJ, applied to cross-market signals only
```

Every backtest must record which latency profile it ran under. Effective observation time is
capture `ts_recv` plus the applicable nonnegative market-data delivery delay; then apply decision
and order-path delays. Do not double-count overlapping cross-venue and delivery terms; specify the
clock domain and which path each term covers. Missing required latency terms block high-fidelity
validation. A strategy that is profitable only
under an optimistic profile has been identified as latency-sensitive, which is itself a finding.

### 1.2 Clock domain

All storage in UTC nanoseconds. Session boundaries, calendars, and expiration cutoffs resolved
through an explicit exchange calendar, never through naive local-time arithmetic. The 17:00 CT
futures session boundary and the 16:00 ET / 16:15 ET equity and option close divergence both cause
silent off-by-one-session bugs when handled by date arithmetic alone.

---

## 2. ES futures

### 2.1 Instrument and reference data

| Item                          | Need      | Fidelity            | Why                                          |
| ----------------------------- | --------- | ------------------- | -------------------------------------------- |
| Point-in-time contract definitions | Required | Timestamped         | Which contracts existed, tick size, multiplier |
| Expiration and last-trade date | Required  | Exact               | Roll and settlement logic                     |
| Contract mapping / roll history | Required | Historical          | Correct continuous series                     |
| Exchange calendar, session hours | Required | Exact, incl. half days | Session boundaries, early closes           |
| Fee schedule                  | Required  | Historical where possible | True economics                          |
| Margin requirements           | Required for portfolio sim | Historical where possible | Capital constraint, not P&L      |

### 2.2 Market data

| Schema                | Need      | Notes                                                            |
| --------------------- | --------- | ---------------------------------------------------------------- |
| Trades (tick)         | Required  | Actual transactions with aggressor side where available           |
| Top of book with sizes (MBP-1) | Required | Spread and displayed liquidity — the fill-realism backbone |
| OHLCV bars            | Required  | Derived from the above, never sourced independently               |
| Daily settlement      | Required  | Settlement is a procedure, not the last print — needed for MTM     |
| Volume                | Required  | Intraday and daily                                                 |
| Open interest         | Required for final validation | Daily, and see the lag caveat below                 |
| Market status events  | Required  | Halts, pauses, pre-open, and abnormal sessions                     |
| Price banding / limit events | Required | See below                                                    |
| MBP-10 (depth)        | Conditional | Only if the strategy is depth-sensitive                          |
| MBO (order-by-order)  | Not initially | Only if profitability depends on queue position               |

**On MBO.** MBO enables queue-position reconstruction, which matters when the difference between
being 15th and 200th in the queue determines whether a resting limit order fills. For breakout,
momentum, mean-reversion, and opening-range strategies holding for minutes to hours, this is
expensive complexity with little decision value. Buy MBP-1; revisit only if a strategy's results
prove sensitive to resting-order fill assumptions. That sensitivity is itself testable without MBO:
if a strategy's P&L collapses when resting limits are assumed to fill only after the price trades
*through* the level rather than *at* it, the strategy is queue-sensitive and needs MBO before it can
be trusted.

**On price banding.** CME rejects orders outside dynamic price bands and applies velocity logic that
can pause the market. Backtests that place aggressive orders during fast moves will simulate fills
that the exchange would have rejected. Capture banding and status events, and have the fill engine
respect them. This is a larger source of phantom fills in ES intraday backtests than slippage
modelling is.

**On open interest lag.** OI is published the following morning for the prior session. Any feature
using OI must consume it with an explicit one-session lag or it is look-ahead. Encode the lag in the
data layer so no strategy can accidentally bypass it.

### 2.3 Continuous series versus tradable contract

Continuous ES is a research construct. It does not trade. The architecture must separate the two:

```
Continuous series  ->  features, indicators, regime classification
        |
   roll map (versioned artifact)
        v
Actual contract (ESH26 / ESM26 / ...)  ->  quotes, trades  ->  fill simulation
```

Two requirements that are usually missed:

1. **The roll rule is a versioned artifact and must run identically in live trading.** A backtest
   rolling on volume crossover and a live system rolling on a calendar date are different systems.
2. **The adjustment method is part of the data contract.** Back-adjusted, ratio-adjusted, and
   unadjusted series produce different values for any feature containing a price *level* — percent
   distance from a moving average, absolute stop distances, round-number logic. Specify one method,
   record it in the dataset manifest, and re-run key results under an alternative method as a
   robustness check.

---

## 3. SPY shares

| Item                          | Need      | Notes                                                  |
| ----------------------------- | --------- | ------------------------------------------------------- |
| Trades                        | Required  | Consolidated tape with condition codes                  |
| NBBO with sizes               | Required  | Same clock as the options data                          |
| Trade condition codes         | Required  | Apply contemporaneous last-sale and volume eligibility separately |
| Round-lot versus odd-lot flag | Required  | Apply point-in-time quote eligibility and keep trades separate from quotes |
| LULD bands and halt state     | Required  | Fill realism during dislocations                        |
| Splits and dividends          | Required  | Point-in-time, with ex-date and pay-date                |
| Corporate actions             | Required  | Point-in-time                                           |

Build NBBO from eligible quotes under the contemporaneous feed and market rules, not trade prints.
Retain valid trades (including odd lots) for applicable volume statistics; use distinct eligibility
rules for last-sale updates and volume. A feed-defined zero-size quote clears or withdraws a side;
it is not executable size or an automatic ingestion failure.

SPY dividends are load-bearing here, not bookkeeping: SPY options are American-style, so dividend
timing drives early-exercise economics on short calls. A system that models SPY options without a
dividend calendar cannot model assignment risk.

---

## 4. SPY options

This is where the requirement becomes demanding, and where most platforms fail.

### 4.1 Why a historical option price alone is nearly useless

Take a plausible rule: *"at 10:05, buy the SPY call with 7–10 DTE closest to 0.35 delta."*

Reproducing that decision historically requires knowing, as of 10:05 and using only information
available at 10:05: which contracts were listed, their strikes and expirations, the SPY price, the
bid and ask for every eligible contract, which of those quotes were firm and tradable, the delta
implied by those quotes, and what could plausibly have been filled. A last-trade price for one
contract answers none of this.

### 4.2 Reference data — point-in-time chain membership

**This is the single most important options requirement.** The historical chain must be
point-in-time: as of instant `t`, exactly the set of contracts listed at `t`, with no knowledge of
strikes listed later.

A chain reconstructed from a modern contract list, or from any source that includes contracts listed
after `t`, injects look-ahead bias into every strike-selection rule. It is a subtle failure because
the resulting backtest looks entirely normal.

| Field                    | Need     |
| ------------------------ | -------- |
| OCC symbol               | Required |
| Underlying               | Required |
| Call/put                 | Required |
| Strike                   | Required |
| Expiration               | Required |
| Exercise style           | Required |
| Settlement type          | Required |
| Multiplier / deliverable | Required |
| First and last trade date | Required |
| Listing timestamp        | Required |

**Universe non-stationarity.** SPY's listed-expiration structure has expanded materially over the
period a long backtest would cover, culminating in every-weekday expirations. A rule that selects
"nearest weekly expiry" means something different in 2015 than in 2026, and 0DTE strategies simply
have no pre-expansion history. Any backtest spanning that transition must either segment at it or
explicitly justify pooling across it. Regime analysis usually covers volatility and rates; it needs
to cover *instrument universe* too.

### 4.3 Market data

| Item                        | Need                | Fidelity                        |
| --------------------------- | ------------------- | ------------------------------- |
| Consolidated NBBO with sizes | Required            | Tick for final validation       |
| Quote condition flags        | Required            | See below                       |
| Per-venue top of book        | Recommended         | Routing and firmness realism    |
| Trades                       | Required            | Tick for final validation       |
| Volume                       | Required for final validation | Daily and intraday              |
| Open interest                | Required for final validation | Daily, lagged                   |
| Synchronized underlying      | Required            | SPY NBBO on the same clock      |

**Quote conditions are not optional.** OPRA quotes can be non-firm, can be crossed or locked, and
can come from a venue in opening rotation. An NBBO computed without filtering these produces
attractive, unexecutable prices — and it produces them disproportionately at the open, which is when
a large share of intraday strategies trade. Every quote must carry its condition flags, and the
tradability filter must be applied before the quote is used for pricing, Greeks, or fills.

**NBBO is an existence proof, not a routing guarantee.** The NBBO tells you a price existed at some
venue. It does not tell you that your broker would have routed there, or that the displayed size was
available to you. For a marketable-limit model, capture size at the inside and, where affordable,
how many venues were quoting it.

### 4.4 Greeks and implied volatility — derive, do not import

Vendor Greeks embed the vendor's model, rate assumption, and dividend assumption. For a system whose
outputs must be reproducible and auditable, derive them from primitives:

```
option NBBO (filtered) + underlying price + strike + expiry
  + historical risk-free curve + dividend schedule
  -> IV -> delta, gamma, theta, vega, rho
```

Keep vendor Greeks where available as an independent cross-check, and make the comparison an
automated QA test rather than a one-off. Divergence beyond tolerance is a signal that an assumption
is wrong somewhere.

**The caveat that matters:** IV derived from a stale, crossed, or one-cent-wide quote is unstable or
meaningless. On a deep OTM contract quoted 0.01 bid / 0.05 ask, the implied volatility spans a wide
range across the spread and the delta is not well determined. A delta-selection rule that ranks the
whole chain will preferentially select exactly these contracts, because unstable estimates produce
extreme values.

Therefore: **quote-quality filtering must happen before delta selection, not after.** Define a
tradability predicate — maximum relative spread, minimum size, quote age, non-crossed, firm — and
select only from contracts that pass it. Record how many candidates were excluded; a strategy whose
target contract routinely fails the filter is not tradable, and finding that out at this stage is
much cheaper than finding it out in production.

### 4.5 Exercise, assignment, and expiration

SPY options are American-style and physically settled into ETF shares. A simulator that models
expiration as "terminal intrinsic value" is wrong for SPY in three ways: it ignores early exercise
of long positions, it ignores early assignment of short positions (dividend-driven on calls), and it
ignores the share position and its overnight gap risk after exercise or assignment.

Required: exercise style and settlement type per contract, an assignment model for short positions
keyed to the dividend calendar and moneyness, resulting share positions carried at market, and
pin-risk handling at expiry.

---

## 5. Cost, fee, and fill modelling

Costs are data, not parameters to be guessed.

| Component                     | Need      | Notes                                                    |
| ----------------------------- | --------- | --------------------------------------------------------- |
| Broker commission schedule    | Required  | Per-contract options, per-side futures                    |
| Exchange and clearing fees    | Required  | Historical schedules where the backtest spans changes     |
| Regulatory fees               | Required  | ORF, SEC, TAF for options and shares                      |
| Assignment and exercise fees  | Required  | Materially changes short-option economics                 |
| Spread cost                   | Derived   | From captured NBBO, not assumed                           |
| Price improvement             | Derived   | See below                                                 |
| Market impact                 | Modelled  | Size-relative to displayed liquidity                      |

**Price improvement deserves explicit treatment.** In retail SPY options order flow, executions
frequently occur inside the NBBO. Assuming you always cross the spread over-penalizes and will kill
strategies that are in fact viable. Assuming mid-price fills under-penalizes and is the classic way
option backtests manufacture edge.

The honest approach is to bound rather than to point-estimate. Run every candidate strategy under at
least three fill regimes and report all three:

| Regime       | Assumption                              | Role                            |
| ------------ | --------------------------------------- | ------------------------------- |
| Pessimistic  | Cross the full spread, plus impact      | Survival floor                  |
| Neutral      | Mid plus a fixed fraction of spread for buys; mid minus that fraction for sells | Central estimate |
| Optimistic   | Mid                                     | Upper bound — never the headline |

The neutral fraction is a declared nonnegative value no greater than one-half of the bid-ask
spread. For an illustrative 99/101 quote and a 0.25 fraction, the neutral buy estimate is 100.50
and the neutral sell estimate is 99.50; costs and impact remain separate. Do not infer that either
price was actually executable.

A strategy is only a candidate for capital if it clears the hurdle under the pessimistic regime. The
gap between pessimistic and optimistic is a direct measure of how much of the apparent edge is an
execution assumption rather than a market phenomenon — report it as a headline number, because for
options strategies it is frequently larger than the edge itself.

**Default fill models are not ground truth.** Backtesting frameworks commonly default to immediate
complete fills and zero slippage. Any framework used here must have its fill and slippage models
explicitly replaced before its output is treated as evidence.

---

## 6. External and derived data

| Dataset                 | Source                                  | Cost | Notes                            |
| ----------------------- | --------------------------------------- | ---- | -------------------------------- |
| Risk-free curve         | US Treasury daily yield curve            | Free | Latest curve demonstrably published and available by simulated decision time |
| Exchange calendars      | Exchange publications                    | Free | Including half days and holidays  |
| Dividend schedule       | Corporate actions feed                   | Low  | Point-in-time                     |

Never assume the observation date equals its publication timestamp. An intraday decision before
the current day's curve is available must use the most recent previously published curve; if the
same-day availability is uncertain, use a documented conservative prior publication rule. Use
versioned point-in-time releases or a recorded availability policy for all external time series.
A synthetic decision at 10:00 must not use a curve published at 16:00 on the same day.

---

## 7. Execution telemetry — the dataset we generate

Every paper and live order records:

| Field                          | Purpose                          |
| ------------------------------ | -------------------------------- |
| Signal timestamp               | What the strategy knew            |
| Decision timestamp             | Internal processing latency       |
| Order submission timestamp     | Our latency                       |
| Broker acknowledgement timestamp | Infrastructure latency          |
| Venue timestamp                | Total path latency                |
| Market NBBO at submission      | Expected fill, for markout        |
| Order type, TIF, limit price   | Fill behaviour                    |
| Requested quantity             | Intent                            |
| Fill sequence, quantity, price | Reality, including partials       |
| Fees, itemized                 | True cost                         |
| Cancel and replace events      | Execution behaviour               |
| Final status                   | Reconciliation                    |
| Markout at +1s, +10s, +60s     | Adverse selection measurement     |

This closes the loop:

```
backtest expected fill -> paper fill -> live fill -> difference
```

The measured difference is what calibrates the slippage model. This is worth more than any further
elaboration of assumed cost models, and it is the only part of the standard that cannot be bought.

---

## 8. Research integrity data

Two records that cost almost nothing and without which the statistical validation layer is
decorative.

### 8.1 The trial ledger

Deflated Sharpe ratio and probability of backtest overfitting both require an honest count of trials.
If 400 parameter configurations were evaluated and 12 are remembered, the deflated statistics are
meaningless — and generous in the wrong direction.

**Every backtest execution is logged automatically**, by the harness rather than by the researcher:
strategy identifier, full parameter set, data version, date range, code commit, fill regime, and
resulting metrics. The trial count fed into DSR and PBO is read from this ledger, never entered by
hand. Human memory of how many things were tried is not admissible evidence.

### 8.2 Pre-registration

Before any paper-trading period begins, commit a hashed record of: the exact strategy configuration,
the expected performance envelope from the backtest, the stopping rule, and the criteria that would
falsify it.

This is the cheapest control in the entire system and it prevents the most common failure in
discretionary-adjacent quant work, which is retrospectively deciding that the paper period validated
the strategy. If the paper period lands outside the pre-registered envelope, that is a result, and
it was defined as a result before it was known.

---

## 9. Fidelity tiers — matching spend to horizon

Holding period helps choose the fidelity of screening data, but does not determine whether
entries, exits, intrabar ordering, or fill assumptions need tick-level evidence. The lower-fidelity
tiers below are research-screening choices, not exemptions from §14 for final validation.

| Holding period    | ES                | SPY options       | Verdict                           |
| ----------------- | ----------------- | ----------------- | --------------------------------- |
| Hours to days     | 1m bars plus BBO  | 1m NBBO           | Screening only; final validation requires the baseline in §14 |
| 15–60 min         | 1s or 1m BBO      | 1m NBBO           | Screening only; tick-level inputs required for final validation |
| 1–15 min          | Tick MBP-1        | Tick NBBO         | Prefer tick even in screening; required for final validation |
| Seconds           | MBP-1 or MBP-10   | Tick NBBO         | High fidelity throughout          |
| Queue-sensitive   | MBO               | Venue-level detail | Materially more expensive        |

For the stated target horizon of minutes to hours, the recommendation is MBP-1 and tick NBBO for
final validation, and no MBO. Spend the difference on history breadth and on options quote fidelity,
which bind harder.

---

## 10. History requirements

Enough history to span structurally different environments, not merely a long unbroken window. The
required coverage is by *regime*, and a dataset that fails to include one is not fixed by extending
the other end.

| Regime                     | Why it must be covered                        |
| -------------------------- | --------------------------------------------- |
| Low volatility, grinding trend | Where trend systems earn                  |
| High volatility            | Where risk models are tested                  |
| Rapid dislocation          | Where fill assumptions break                  |
| Rate transitions           | Where option pricing assumptions bind         |
| Extended range-bound       | Where trend systems bleed                     |
| Recent market structure    | Where the strategy will actually trade        |

Practically: roughly ten years for ES where the strategy concept remains structurally comparable,
and for SPY options the available history from the early 2010s onward — with the standing caveat
that early-period options market structure differs enough from the present that results there are
weaker evidence than their sample size suggests.

**Recency weighting.** Where evidence from 2014 and evidence from 2025 conflict, the recent evidence
governs. Older data is for robustness testing, not for headline performance.

---

## 11. Acquisition sequence

The controlling insight: **breadth and fidelity are purchased separately, and fidelity is purchased
last, on samples, only for survivors.**

**Stage 1 — Breadth, low cost.** Use an integrated platform's bundled minute data across ES, SPY, and
SPY options to generate and, mostly, to kill candidate strategies. Most candidates die here, and
they should die as cheaply as possible. Nothing produced at this stage is evidence of an edge; it is
only evidence of what is *not* worth paying to examine.

**Stage 2 — Fidelity, on sampled windows.** For survivors, do not buy ten years of tick data. Buy
three to five non-contiguous high-fidelity windows chosen to span regimes — a high-volatility
period, a quiet period, a rate transition, a recent period — totalling perhaps sixty to ninety
trading days. Re-run the strategy on full-fidelity data over those windows and compare against the
low-fidelity result.

That comparison is the decision point, and it is the most informative single test in this document.
If the minute-bar result and the tick result agree within pre-registered tolerance, the cheap data
may be adequate for continued screening of this strategy. Agreement on sampled windows does not
establish full-history fidelity or waive §14 before final validation. If no further research is
planned, no additional purchase is needed. If they diverge, the divergence localizes the
problem — usually to fill assumptions or to quote quality — and the strategy either gets fixed or
gets discarded. Either outcome is worth far more than the cost of the sample.

**Stage 3 — Contiguous history, one survivor at a time.** Buy extended high-fidelity history only
for a strategy that has cleared Stage 2 and is a genuine candidate for capital.

**Stage 4 — Live entitlements.** Separate budget line, recurring, and see the licensing section.

Passing research gates does not authorize spending, account changes, or order submission. Before any
separately authorized purchase, use the vendor's cost-estimation endpoint against the exact symbols, schemas,
and date ranges. Do not estimate from a per-gigabyte rate — SPY is among the highest-message-rate
roots in the entire US options market, with every strike across daily expirations quoting
continuously, so intuitions calibrated on ordinary symbols understate it substantially.

---

## 12. Vendor and platform notes

Verified where possible in this session; items I could not verify are marked. Databento's and
QuantConnect's own sites were not reachable from this environment, so their figures below come from
secondary sources or from prior research and must be confirmed against the vendor before purchase.

**Integrated research platform (QuantConnect / LEAN).** Bundled AlgoSeek US equity options history
begins January 2012 at *minute* frequency; US futures history begins May 2009 and is available from
tick to daily. The free tier includes unlimited backtesting with data, on a constrained node. This
is a good Stage 1 environment: the security master, corporate actions, and contract mapping plumbing
already exists. It is not a Stage 2 environment for options, because minute-frequency options data
cannot answer the tick-fidelity question. Its default fill models must be replaced before its output
is treated as evidence.

**Raw-data backbone (Databento).** Provides the required primitives directly: point-in-time
instrument definitions, MBP-1, trades, statistics including settlement and open interest, and status
events, across both CME and OPRA under one interface. Deliberately does not supply Greeks, which
suits the derive-our-own requirement. This is the Stage 2 and Stage 3 backbone.

**Correction to the earlier plan, and it affects budgeting:** historical data remains pay-as-you-go,
but usage-based pricing for *live* CME data was discontinued in April 2025. Live CME now requires a
subscription — reported at $179/month, rising to $199/month on renewal following a June 2026 pricing
update. Stage 4 therefore carries a recurring floor that a one-time budget does not cover. Confirm
current figures directly with the vendor. Per-gigabyte historical rates and new-account credits
quoted in earlier research could not be verified here and should not be relied on for planning.

**Options specialist (ThetaData).** Standard at $80/month for tick-level trade and quote data with
eight years of history; Pro at $160/month with twelve years. A strong option if the project were
options-only. Given that the universe spans futures, shares, and options, a single vendor covering
all three reduces the reconciliation burden — which is real work, not a rounding error.

**Derived-analytics vendors (ORATS and similar).** Well-suited to daily and swing options research
with pre-computed surfaces. Less aligned here, because the requirement is to derive Greeks from
primitives for reproducibility, which makes a derived-data product a cross-check rather than a
foundation.

---

## 13. Licensing and the "user shareable" constraint

This constrains product architecture and must be settled before building, not after.

| Model                                              | Feasibility                          |
| -------------------------------------------------- | ------------------------------------ |
| Internal research use only                          | Straightforward                      |
| Users run the tool with their own data entitlements | Feasible, and the recommended design |
| We display or redistribute live quotes to users     | Requires exchange redistribution licensing; substantially higher recurring cost |

Non-display, display, and redistribution are distinct licence categories with distinct exchange
fees, and redistribution of OPRA and CME data to external users is expensive enough to be a business
decision rather than a technical one.

**Recommended architecture:** each user connects their own broker and data entitlement. The product
supplies the algorithms, analytics, signals, validation framework, and interface — not the market
data. This keeps the product from accidentally becoming a market-data redistribution business.

**A subtlety worth checking with counsel:** derived values may still be derived works of licensed
data. Shipping our computed IV surface or feature set to users is not automatically outside the
scope of the licence merely because it is not raw quotes. Verify before designing a feature that
distributes derived data.

---

## 14. Minimum production-grade data package

The baseline standard for production-grade validation, not the Stage 1 screening tier. A strategy
may not be described as validated until every applicable line is satisfied, including the research
acceptance gates in `data-acceptance-tests.md`. Paper evidence does not establish live execution.

- **ES:** point-in-time definitions, tick trades, MBP-1 with sizes, roll map, settlement, volume,
  lagged open interest, calendar, status and banding events, fee and margin schedules.
- **SPY:** trades with condition codes, NBBO with sizes and round-lot flags, LULD and halt state,
  splits, dividends, corporate actions.
- **SPY options:** point-in-time chain definitions, consolidated NBBO with sizes and condition flags,
  trades, volume, lagged open interest, exercise and settlement terms.
- **Derived in-house:** IV, Greeks, volatility surface, spread and liquidity metrics, tradability
  filter, bars, features — all reproducible from raw inputs by versioned code.
- **External:** historical risk-free curve, exchange calendars.
- **Execution:** full order and fill telemetry with latency and markouts.
- **Research integrity:** automatic trial ledger, pre-registration records.
- **Audit:** immutable raw snapshots, versioned derived datasets, code commit, and a deterministic
  backtest manifest sufficient to reproduce any historical result exactly.

---

## 15. Architecture that follows from the requirement

```
        Stage 1 breadth                    Stage 2/3 fidelity
   integrated platform data            raw vendor data (CME + OPRA)
   minute bars, broad history          definitions, MBP-1, NBBO, trades
              |                                     |
              +------------------+------------------+
                                 |
                        CANONICAL DATA LAYER
              immutable raw | reference | derived, versioned
                                 |
                   +-------------+-------------+
                   |             |             |
              tradability     IV/Greeks     features
               filter                        and bars
                                 |
                         STRATEGY ENGINE
                                 |
                        VALIDATION ENGINE
          walk-forward | CPCV | DSR/PBO from trial ledger
              | Monte Carlo | cost and latency stress
                                 |
                     PAPER TRADING (pre-registered)
                                 |
                       LIVE RECONCILIATION
                    backtest vs paper vs live markouts
                                 |
                           PRODUCTION
```

The platform question is downstream of this. Any platform that cannot supply point-in-time option
chains, condition-flagged NBBO, receive-side timestamps, and a replaceable fill model is disqualified
regardless of its other merits — and that single criterion resolves most of the platform comparison
without further debate.
