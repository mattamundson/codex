# Data Acceptance Tests

Companion to `data-requirements.md`. A specification without executable checks is an aspiration.
Every dataset must pass the checks applicable to its declared acquisition stage. A Stage 1 pass
supports screening only, not evidence of an edge. See §9 for capability-specific gates.

Each check states what it catches. Checks are run at ingestion, and re-run whenever a dataset
version changes. Apply the specified severity and record the outcome; a failed BLOCK check
prevents promotion. QUARANTINE excludes affected rows or sessions and requires remaining coverage
to pass all applicable BLOCK checks. WARN requires documented disposition and human sign-off before
promotion; a warning is not automatically a dataset failure.

Severity: **BLOCK** prevents use of the dataset. **QUARANTINE** excludes the affected rows or
sessions and records the exclusion. **WARN** records and requires human sign-off.

---

## 1. Structural integrity

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Sequence numbers follow the vendor-declared sequence domain and ordering rules | Dropped or reordered packets | BLOCK |
| No unexplained gaps in the complete sequence domain; account for vendor-declared resets and documented filtering | Silent data loss | BLOCK |
| `ts_recv >= ts_event` for every record | Clock or capture misconfiguration | BLOCK |
| `ts_recv - ts_event` distribution within plausible bounds | Wrong timestamp field mapped | BLOCK |
| All timestamps UTC, nanosecond resolution preserved | Truncation during ingest | BLOCK |
| Every expected instrument/session within the pre-declared acquisition windows has the required coverage; every data date is in the declared window and calendar | Missing sessions, phantom sessions | BLOCK |
| Half days show early close, not a full session | Calendar handling bugs | BLOCK |

For non-contiguous Stage 2 samples, declare the instrument universe, coverage windows, and required
lookback/warm-up before ingestion. Gaps between planned windows are not missing sessions. An
unexplained missing expected session inside a window is a failure; document no-trade intervals and
calendar exceptions with evidence. Do not reduce the declared window after observing gaps.

The timestamp-ordering check is worth running loudly. A dataset where `ts_event` has been mapped to
the field the strategy reads produces a backtest with free look-ahead on every event, and nothing
else about the data will look wrong.

---

## 2. Quote sanity

| Check | Catches | Severity |
| ----- | ------- | -------- |
| Bid <= ask on every quote, or the record carries a crossed-market flag | Bad NBBO construction | QUARANTINE |
| Relative spread within instrument-specific bounds | Stale or erroneous quotes | QUARANTINE |
| Quote sizes nonnegative and within plausible bounds; zero-size sides follow feed semantics and cannot supply executable liquidity | Field misalignment or phantom liquidity | BLOCK |
| Trades fall within the prevailing quote plus tolerance | Timestamp misalignment between trade and quote streams | WARN, investigate |
| NBBO uses eligible quotes under the point-in-time feed rules, never trade prints; last-sale and volume use their own trade-condition rules | Prints or ineligible quotes used as executable BBO | BLOCK |
| Condition flags present and non-null on every options quote | Unfiltered non-firm quotes | BLOCK |
| Rate of crossed or locked NBBO within historical norms | Venue rotation or bad venue data | WARN |

A feed-defined zero-size quote is a valid state update, not a corrupt record. Do not divide by its
size, treat a cleared side as executable, or infer positive liquidity. For equities, preserve valid
odd-lot trades for eligible volume statistics and apply contemporaneous last-sale eligibility rules
separately from quote eligibility. An odd-lot trade is not a quote.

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
| Rate curves and all other external inputs use publication/availability timestamps no later than the decision time | Look-ahead in external data | BLOCK |

**Deliberate look-ahead probe.** Use a controlled chain fixture with one eligible contract known at
`t` and a more attractive contract whose listing or definition availability is strictly after `t`.
Assert exact chain membership as of `t`: the future contract must be absent even if the unrestricted
modern list would select it. Repeat at the future contract's known availability time, when it may
be admitted if otherwise eligible. Reject results that change when an unavailable future record is
added to the input. Differences between historical and modern selections alone are diagnostic, not
proof of point-in-time correctness.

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
| Continuous series reconciles to the mapped contract using the manifest's adjustment method on non-roll days | Roll map or adjustment errors | BLOCK |
| Roll dates in the map match the versioned roll rule applied to its declared point-in-time inputs (calendar, volume, or other specified source) | Roll rule drift | BLOCK |

For continuous futures, compare the unadjusted series directly to the mapped raw contract. For
back-adjusted or ratio-adjusted series, independently apply the versioned roll map, adjustment
method, factors or offsets, and reference date from the manifest to raw contract prices, then
compare within a pre-specified instrument tolerance. An unknown adjustment method, missing factor,
or mismatch blocks reconciliation. Do not use adjusted prices for fills or relax the separate roll-date check.

Illustrative acceptance cases (synthetic): a raw price of 100 with an additive adjustment of +5
must reconcile to 105; with a ratio factor of 1.10 it must reconcile to 110. A raw unadjusted
series must reconcile to 100. An adjusted value of 104 in the first case fails with a tolerance
smaller than 1; an incorrect mapped contract or missing adjustment metadata also fails.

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
| Fill price respects the order's limit, prevailing executable market, and declared regime-specific price-improvement rule | Impossible fills or unmodelled price improvement | BLOCK |
| No fill during a halt or outside session hours | Ignoring status events | BLOCK |
| No aggressive order filled outside CME price bands | Phantom fills in fast markets | BLOCK |
| Simulated fills cannot reuse the same eligible liquidity; per-level consumption is bounded by displayed or otherwise model-eligible size at the applicable event time and evidenced replenishment | Infinite liquidity or double counting | BLOCK |
| Controlled resting-order scenarios produce the specified fills and non-fills under each declared fill regime | Default fill-everything model or arbitrary dropped orders | BLOCK |
| Versioned market-data delivery and execution latency profile applied on every applicable observation and order path | Zero-latency execution or premature observation | BLOCK |
| Cross-venue signals carry the cross-venue latency term | Speed-of-light violations | BLOCK |
| Results produced under all three fill regimes | Single-assumption reporting | BLOCK |

Price improvement inside a valid spread is permitted only when the declared fill regime explicitly
models it, the order is eligible, and order limits, venue/size constraints and latency all hold.
For a synthetic 99/101 quote, a neutral marketable buy at 100.50 or an optimistic buy at 100 is
permitted by the corresponding assumptions; a pessimistic buy crosses at 101 before any separate
adverse impact, and the sell side is symmetric. No regime grants better-than-bid prices to buyers
or better-than-ask prices to sellers without separately justified executable evidence. A limit buy
at 100 must never fill above 100 in any regime. Reject price improvement not allowed by the
manifest and report all three models separately; a permissible simulated fill is not a verified
actual execution.

The resting-limit check uses deterministic synthetic event streams with known expected outcomes.
For the conservative trade-through model, a resting buy at 100 that sees no eligible trade at or
below 100 before cancellation must remain unfilled; a trade at 100 alone also must not fill it under
that model. In a controlled case with sufficient available size and all other fill constraints satisfied, an
eligible trade below 100 after activation and before cancellation must produce the expected fill. A trade-through after cancellation must
not fill. Construct equivalent sell-side cases. Include partial-size and latency cases, and assert
expected outcomes for each configured regime rather than assuming the same rule for every regime.
For example, if 5 eligible units are displayed, two simulated fills of 3 and 2 consume that
liquidity. A further unit before evidenced replenishment must not fill against the same quote.
After a fresh eligible 4-unit replenishment, a cumulative total of up to 9 may be valid, subject
to queue assumptions; do not infer iceberg or hidden size from a static displayed quote. At
coarser fidelity, apply the declared conservative model and record its uncertainty instead of
claiming exact queue reconstruction.
A run where every order legitimately trades through can have a 100% fill rate; record the rate for
diagnostics, but do not use an aggregate ceiling as a blocking test. Dropping an arbitrary valid fill
to force a lower rate must fail the controlled positive cases.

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

**Stage 1 to Stage 2** — candidates eligible for a separate high-fidelity data acquisition decision:

- Declare minute-data capabilities and timestamp conventions in the dataset manifest. Require
  valid UTC bar intervals, unique instrument/interval keys, expected calendar coverage (including
  half days), coherent OHLC and nonnegative volume; reconcile gaps against documented no-trade
  intervals or vendor coverage. Ensure features can only see completed bars when available to
  the strategy, not future or still-forming bars. Unknown timing semantics block screening.
- Apply §1 and §2 checks supported by the declared data. Where quote aggregates exist, validate
  the fields and spread/size constraints they actually support. Do not infer per-event timestamps,
  sequence completeness, quote condition flags, or prevailing tick quotes from minute aggregates.
  Log each raw-event-only check as `DEFERRED_STAGE_2` with its reason and required schema; missing
  fields required for minute-level checks are failures, not deferrals. A fixture with valid minute
  bars and no raw sequence or quote flags may pass this capability gate; a duplicate interval or
  a future-visible bar fails. A Stage 2 dataset missing mandatory raw flags or sequence coverage fails.
- Require applicable point-in-time reference-data checks (§3), including chain membership and
  availability of any feature used; if the strategy needs unavailable reference data, reject that
  candidate rather than assume correctness. Require §7 research-stage ledger and reproducibility
  checks; paper pre-registration and live markouts are checked in their respective later stages.
- Require walk-forward and pessimistic minute-level execution sensitivity to survive the
  pre-registered screening criteria. The trial count must be ledger-derived, with any effective
  independent-trial estimation documented. Use the standard probability-valued Deflated Sharpe
  Ratio (DSR), not a signed Sharpe; pre-register a threshold of at least 0.95 and the calculation
  assumptions before screening. Missing, non-finite or out-of-range DSR blocks promotion; a value
  below the threshold fails. For a threshold of 0.95, synthetic values 0.10 and 0.94 fail, 0.95
  and 0.99 pass this check only. See [Bailey and López de Prado, 2014](https://davidhbailey.com/dhbpapers/deflated-sharpe.pdf).

Passing Stage 1 indicates a candidate is worth considering for further research, not verified
edge, executable quote fidelity, or authorization to purchase data.

**Stage 2 to Stage 3** — worth buying extended history:
All applicable §1–3 and §7 checks remain required, and every raw-event check deferred from
Stage 1 must now pass on the declared high-fidelity schemas, including quote conditions, event and
receive timestamps, and feed-sequence coverage under vendor reset rules. Sections 4, 5, and 6 pass
on the sampled windows; low-fidelity and high-fidelity results agree within pre-specified tolerance,
or the divergence is understood and corrected; per-regime results are reported. Repeat the
pre-registered research-integrity and confidence checks for the high-fidelity evaluation. No
unresolved required deferral may be carried into Stage 3.

**Stage 3 to paper** — worth running forward:
all research and high-fidelity checks pass on contiguous history, including the pre-registered
confidence gate; pre-registration record committed before the first paper fill; latency sensitivity
characterized. Live-only telemetry is not evidence that can exist at this stage.

**Paper to live** — eligibility for a separate, explicitly authorized decision only:
paper results land inside the pre-registered envelope; simulated slippage and paper markouts are
consistent with the pessimistic model. Do not present paper fills as measured live execution.
Actual live slippage and markouts, if live validation is separately authorized, must be monitored
against the pre-registered limits before any further promotion. None of these gates authorize
purchases, brokerage changes, or live order submission.

At every gate, failing is the expected outcome. The purpose of the gates is to make failure cheap
and early rather than expensive and late.
