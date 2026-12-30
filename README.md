# ordered-float

Provides several wrapper types for `Ord` and `Eq` implementations on f64 and friends.

* [API documentation](https://docs.rs/ordered-float)
* [Release notes](https://github.com/reem/rust-ordered-float/releases)

## no_std

To use `ordered_float` without requiring the Rust standard library, disable
the default `std` feature:

```toml
[dependencies]
ordered-float = { version = "5.0", default-features = false }
```

If you still want to have access to the `Pow` and `Float` traits, enable the `libm` feature.

## Optional features

The following optional features can be enabled in `Cargo.toml`:

* `libm`: When not using the `std` feature, enable the `libm` feature of `num-traits` to still access the `Pow` and `Float` traits.
* `arbitrary`: Implements the `arbitrary::Arbitrary` trait.
* `borsh`: Adds implementations for traits provided by the `borsh` crate.
* `bytemuck`: Adds implementations for traits provided by the `bytemuck` crate.
* `derive-visitor`: Adds implementations for traits provided by the `derive-visitor` crate.
* `facet`: Derives the `facet::Facet` trait for the wrapper types.
* `num-cmp`: Implements the `num_cmp::NumCmp` trait.
* `proptest`: Implements the `proptest::Arbitrary` trait.
* `rand`: Adds implementations for various distribution types provided by the `rand` crate.
* `rkyv`: Alias for `rkyv_32` (rkyv 0.7).
* `rkyv_16`: Implements rkyv 0.7's `Archive`, `Serialize` and `Deserialize` traits with `size_16`.
* `rkyv_32`: Implements rkyv 0.7's `Archive`, `Serialize` and `Deserialize` traits with `size_32`.
* `rkyv_64`: Implements rkyv 0.7's `Archive`, `Serialize` and `Deserialize` traits with `size_64`.
* `rkyv_ck`: Implements the `bytecheck::CheckBytes` trait for rkyv 0.7 when one of its size features is enabled.
* `rkyv_08`: Alias for `rkyv_08_32` (rkyv 0.8).
* `rkyv_08_16`: Implements rkyv 0.8's `Archive`, `Serialize` and `Deserialize` traits with `pointer_width_16`.
* `rkyv_08_32`: Implements rkyv 0.8's `Archive`, `Serialize` and `Deserialize` traits with `pointer_width_32`.
* `rkyv_08_64`: Implements rkyv 0.8's `Archive`, `Serialize` and `Deserialize` traits with `pointer_width_64`.
* `rkyv_08_ck`: Enables the `bytecheck::CheckBytes` implementations for rkyv 0.8 when one of its pointer-width features is enabled.
* `schemars`: Implements the `schemars::JsonSchema` trait from schemars 0.8 (requires `std`).
* `schemars1`: Implements the `schemars::JsonSchema` trait from schemars 1.x (requires `std`).
* `serde`: Implements the `serde::Serialize` and `serde::Deserialize` traits.
* `speedy`: Implements `speedy`'s `Readable` and `Writable` traits.

## License

MIT
