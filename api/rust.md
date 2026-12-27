# Rust

The native crate. Fold a `FeatureSpec` over a universe with `build`, or drive a
`FeatureStore` handle with the JSON command protocol every other binding uses.

```bash
cargo add wickra-feature-store-core
```

```rust
use std::collections::BTreeMap;
use wickra_feature_store_core::{build, FeatureSpec, SymbolInput};

let spec = FeatureSpec::from_json(SPEC).expect("valid spec");

let mut data: BTreeMap<String, SymbolInput> = BTreeMap::new();
// ... fill `data`: a symbol's `Vec<Candle>` becomes its input with `.into()` ...

let matrix = build(&data, &spec).expect("build");
println!("columns: {:?}", matrix.columns);
```

## More

- [crates.io/crates/wickra-feature-store](https://crates.io/crates/wickra-feature-store) · [docs.rs](https://docs.rs/wickra-feature-store)
- [Source & examples](https://github.com/wickra-lib/wickra-feature-store/tree/main/examples/rust)
- [Features & labels](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/FEATURES.md) · [Output formats](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/OUTPUT_FORMATS.md)
