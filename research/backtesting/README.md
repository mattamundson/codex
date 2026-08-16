# Backtesting Research

Working notes and specifications for the futures and options backtesting, validation, and execution
research effort. This directory is documentation only; it contains no code and is unrelated to the
rest of this repository's build.

## Contents

- [`data-requirements.md`](./data-requirements.md) — the market data standard. Defines what data is
  required for ES futures, SPY shares, and SPY options; the fidelity tier appropriate to each
  strategy horizon; the acquisition sequence; and the licensing constraints that bound product
  architecture.
- [`data-acceptance-tests.md`](./data-acceptance-tests.md) — the executable checks any dataset must
  pass before results derived from it count as evidence, plus the promotion gates between research
  stages.

## Premise

The platform decision is downstream of the data standard. Rather than choosing a backtesting
platform and accepting whatever fidelity it offers, these documents define the standard a
trustworthy system requires and let that standard eliminate platforms that cannot meet it.

The system's goal is not to find an edge. It is to make the verdict on a candidate strategy
trustworthy — and in particular to make a negative verdict trustworthy, so that capital is not
committed to noise.

## Status

Draft, under review. Vendor pricing and coverage figures cited in `data-requirements.md` are marked
where they could not be verified directly and must be confirmed with the vendor before any purchase.
