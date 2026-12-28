# About Wickra Feature Store

Wickra Feature Store folds OHLCV and microstructure event streams into ML-ready
feature/label matrices over the 495 streaming indicators the backtest registry resolves. A
build is a JSON document — **data, not code** — so the exact same feature build
runs in every one of ten languages and returns byte-for-byte identical results.

## What makes it different

- **The build is data.** A serde `FeatureSpec` — a `universe`, an ordered list of
  indicator / price / microstructure feature columns, and forward-looking label
  columns.
- **495 indicators.** Any feature column can reference any of them by name (`Rsi`,
  `Ema`, `Macd`, `BollingerBands`, …), emitted one row per bar.
- **Forward-looking labels.** Forward returns over a horizon and triple-barrier
  labels are computed from future bars and aligned to the row that predicts them.
- **Parallel and deterministic.** The universe is folded in parallel with rayon, or
  sequentially on the WASM path — both produce a byte-identical matrix, pinned by a
  golden corpus in CI. Optional z-score / min-max column scaling is part of the spec.

## Why it exists

Feature engineering for market data is usually one language, one hard-coded
pipeline. Wickra Feature Store defines the feature surface **once**, in Rust, and
exposes it as a JSON-over-C-ABI data API to Rust, Python, Node.js, WASM and — over
a C ABI — C, C++, C#, Go, Java and R. The spec itself is portable JSON, so the same
pipeline runs anywhere, and columnar output (CSV, Arrow, Parquet) drops straight
into a training pipeline.

## Open source

The matrix core and the CLI that writes it as JSON, CSV, Arrow or Parquet are in
[wickra-lib/wickra-feature-store](https://github.com/wickra-lib/wickra-feature-store).
License:
[MIT](https://github.com/wickra-lib/wickra-feature-store/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-feature-store/blob/main/LICENSE-APACHE).

## Disclaimer

Wickra Feature Store turns market data into features and labels; a model trained on
them is yours to validate.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
