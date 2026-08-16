# Data Acceptance Tests

Companion to `data-requirements.md`. A specification without executable checks is an aspiration.
Every dataset must pass these before any strategy result derived from it is treated as evidence.

Each check states what it catches. Checks are run at ingestion, and re-run whenever a dataset
version changes. Failures block promotion of the dataset, not merely warn.

Severity: **BLOCK** prevents use of the dataset. **QUARANTINE** excludes the affected rows or
sessions and records the exclusion. **WARN** records and requires human sign-off.

---

## 1. Structural integrity

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Sequence numbers monotonic within session and instrument | Dropped or reordered packets | BLOCK |
| No gaps in feed sequence beyond vendor-declared resets | Silent data loss | BLOCK |
| `ts_recv >= ts_event` for every record | Clock or capture misconfiguration | BLOCK |
| `ts_recv - ts_event` distribution within plausible bounds | Wrong timestamp field mapped | BLOCK |
| All timestamps UTC, nanosecond resolution preserved | Truncation during ingest | BLOCK |
| Every session in the exchange calendar has data; every data date is in the calendar | Missing sessions, phantom sessions | BLOCK |
| Half days show early close, not a full session | Calendar handling bugs | BLOCK |

The timestamp-ordering check is worth running loudly. A dataset where `ts_event` has been mapped to
the field the strategy reads produces a backtest with free look-ahead on every event, and nothing
else about the data will look wrong.

---

## 2. Quote sanity

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Bid <= ask on every quote, or the record carries a crossed-market flag | Bad NBBO construction | QUARANTINE |
| Relative spread within instrument-specific bounds | Stale or erroneous quotes | QUARANTINE |
| Quote sizes positive and within plausible bounds | Field misalignment | BLOCK |
| Trades fall within the prevailing quote plus tolerance | Timestamp misalignment between trade and quote streams | WARN, investigate |
| Odd-lot prints excluded from NBBO construction for shares | Non-quotable prints treated as quotable | BLOCK |
| Condition flags present and non-null on every options quote | Unfiltered non-firm quotes | BLOCK |
| Rate of crossed or locked NBBO within historical norms | Venue rotation or bad venue data | WARN |

The trade-versus-quote check deserves attention rather than automatic suppression. A persistent
pattern of trades outside the prevailing quote usually means the two streams are misaligned in time
by a fixed offset, and that offset silently biases every fill in the backtest.

---

## 3. Reference-data point-in-time correctness

The most consequential category, because failures here are invisible in the data itself.

| Check | Catches | Severity |
| ----- | ------- | -------- |
| No contract appears in a chain snapshot before its listing timestamp | Look-ahead in strike selection | BLOCK |
| No contract appears after its last trade date | Phantom instruments | BLOCK |
| Chain membership reconstructed as of `t` uses only records known at `t` | Look-ahead via modern contract list | BLOCK |
| Strike coverage widens and narrows plausibly with underlying moves | Backfilled chains | WARN |
| Expiration counts per date match the known listing regime for that era | Universe non-stationarity unhandled | WARN |
| Every traded or quoted OCC symbol resolves to a definition record | Orphaned instruments | BLOCK |
| Open interest consumed with a full-session lag | Look-ahead via same-day OI | BLOCK |
| Corporate actions applied with correct ex-date, not pay-date | Off-by-one in adjusted prices | BLOCK |

**Deliberate look-ahead probe.** Beyond passive checks, run an adversarial test: construct a query
for the chain as of a date, and separately construct one using the full modern contract list. If the
selected contract differs, the point-in-time path is working. If it never differs across a sample of
dates, the point-in-time path is probably not actually being used.

---

## 4. Cross-source reconciliation

Run whenever the same instrument is available from two sources — which is the normal case during
Stage 2, when low-fidelity and high-fidelity data overlap.

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Bars derived from tick data match vendor-supplied bars within tolerance | Bar construction or session-boundary errors | BLOCK on mismatch |
| Daily volume agrees across sources within tolerance | Missing prints, wrong condition filtering | WARN |
| Settlement price matches the exchange-published settlement | Using last trade as settlement | BLOCK |
| In-house Greeks agree with vendor Greeks within tolerance | Rate, dividend, or model error | WARN, must be explained |
| Continuous series matches the underlying contract on non-roll days | Roll map errors | BLOCK |
| Roll dates in the map match the roll rule applied to the volume data | Roll rule drift | BLOCK |

The Greeks reconciliation is a genuine cross-check rather than a formality: the two computations
share no code and differ in assumptions, so agreement is informative and disagreement localizes to
the rate curve, the dividend schedule, or the pricing model.

---

## 5. Tradability filter validation

The filter that determines which option contracts a strategy may select. It needs its own tests,
because a filter that is too permissive silently readmits untradeable contracts.

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Filter is applied before delta or IV is used for selection | Selection on unstable estimates | BLOCK |
| Exclusion rate per session recorded and within historical norms | Filter drift or data degradation | WARN |
| Contracts selected by any strategy have quoted size >= intended order size | Selecting untradeable contracts | BLOCK |
| IV solver convergence rate tracked; non-converged contracts excluded | Garbage Greeks entering selection | BLOCK |
| IV computed at bid, mid, and ask; selection stable across the three | Delta selection driven by spread width | WARN |

The last check is the sharpest diagnostic in this document for options strategies. If the contract
chosen as "closest to 0.35 delta" changes depending on whether IV is computed at the bid, the mid,
or the ask, then the selection rule is being driven by quote noise rather than by the market's view,
and the strategy's results will not survive contact with live execution.

---

## 6. Execution realism validation

Run against the fill engine, not the raw data.

| Check | Catches | Severity |
| ----- | ------- | -------- |
| No fill at a price better than the prevailing quote allowed | Fills through the book | BLOCK |
| No fill during a halt or outside session hours | Ignoring status events | BLOCK |
| No aggressive order filled outside CME price bands | Phantom fills in fast markets | BLOCK |
| Cumulative fill size at a price level <= displayed size at that level | Infinite liquidity assumption | BLOCK |
| Fill rate for resting limit orders below 100% | Default fill-everything model still active | BLOCK |
| Latency profile applied on every order path | Zero-latency execution | BLOCK |
| Cross-venue signals carry the cross-venue latency term | Speed-of-light violations | BLOCK |
| Results produced under all three fill regimes | Single-assumption reporting | BLOCK |

The resting-limit check catches the most common single failure mode when a framework's defaults have
not been replaced: a fill model that fills everything immediately will pass most other checks while
producing results that have no relationship to anything tradable.

---

## 7. Research integrity

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Every backtest execution appears in the trial ledger | Undercounted trials inflating DSR | BLOCK |
| Trial count used in DSR and PBO read from the ledger, never supplied by hand | Selective memory | BLOCK |
| Every result references a data version, code commit, and fill regime | Irreproducible results | BLOCK |
| Re-running a manifest reproduces prior metrics bit-for-bit | Non-determinism | BLOCK |
| Paper-trading periods have a pre-registration record predating the first fill | Retrospective goalpost movement | BLOCK |
| Live markouts compared against backtest assumptions on a schedule | Undetected model decay | WARN |

Determinism is worth enforcing strictly. Once results cannot be reproduced exactly, no other check
in this document can be trusted, because there is no fixed object to test.

---

## 8. Regime coverage

Run against the evaluation window rather than the raw data, before a result is reported.

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Evaluation window spans at least one high-volatility and one low-volatility regime | Regime-specific overfit | WARN, must be justified |
| Evaluation window includes a rate-transition period for rate-sensitive strategies | Untested pricing assumptions | WARN |
| Options strategies do not pool across the listed-expiration expansion without justification | Non-stationary universe | WARN |
| Performance reported per regime, not only in aggregate | Aggregate masking regime failure | BLOCK |
| Recent-period performance reported separately and weighted most heavily | Stale evidence driving decisions | BLOCK |

Per-regime reporting is a blocking requirement rather than a nicety. An aggregate Sharpe that
averages a strong pre-2020 period with a flat recent one describes a strategy that no longer works,
and the aggregate is the number most likely to be acted on.

---

## 9. Promotion gates

A strategy advances only by clearing every gate for its stage.

**Stage 1 to Stage 2** — worth spending money on high-fidelity data:
sections 1, 2, 3, 7 pass on the low-fidelity dataset; result survives walk-forward; result survives
the pessimistic fill regime; trial count is ledger-derived and DSR remains positive after deflation.

**Stage 2 to Stage 3** — worth buying extended history:
sections 4, 5, 6 pass; low-fidelity and high-fidelity results agree within tolerance on the sampled
windows, or the divergence is understood and corrected; per-regime results are reported.

**Stage 3 to paper** — worth running forward:
all sections pass on contiguous high-fidelity history; pre-registration record committed; latency
sensitivity characterized.

**Paper to live** — worth capital:
paper results land inside the pre-registered envelope; measured live slippage is within the
pessimistic model; markouts show no unexplained adverse selection.

At every gate, failing is the expected outcome. The purpose of the gates is to make failure cheap
and early rather than expensive and late.
