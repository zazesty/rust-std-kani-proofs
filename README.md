# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 488
- **Unsafe functions covered:** 483
- **Challenges touched:** 23

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-25 | #273 | `core::core::result::Result::unwrap_unchecked` | `check_result_unwrap_unchecked` | yes | 34.8 | 1603.4 |
| 2026-12-25 | #273 | `core::core::result::Result::unwrap_err_unchecked` | `check_result_unwrap_err_unchecked` | yes | 34.78 | 1602.3 |
| 2026-12-25 | #273 | `core::core::pin::pin_new_unchecked_in_helper` | `check_pin_new_unchecked_in_helper` | yes | 34.99 | 1602.4 |
| 2026-12-25 | #273 | `core::core::pin::Pin::new_unchecked` | `check_pin_new_unchecked` | yes | 34.88 | 1603.4 |
| 2026-12-25 | #273 | `core::core::pin::Pin::map_unchecked_mut` | `check_pin_map_unchecked_mut` | yes | 34.98 | 1602.0 |
| 2026-12-25 | #273 | `core::core::pin::Pin::map_unchecked` | `check_pin_map_unchecked` | yes | 35.1 | 1602.5 |
| 2026-12-25 | #273 | `core::core::pin::Pin::into_inner_unchecked` | `check_pin_into_inner_unchecked` | yes | 35.0 | 1602.3 |
| 2026-12-25 | #273 | `core::core::pin::Pin::get_unchecked_mut` | `check_pin_get_unchecked_mut` | yes | 34.74 | 1602.9 |
| 2026-12-25 | #273 | `core::core::option::Option::unwrap_unchecked` | `check_option_unwrap_unchecked` | yes | 35.6 | 1601.3 |
| 2026-12-25 | #273 | `core::core::num::NonZero<usize>::unchecked_add` | `check_nonzero_usize_unchecked_add` | yes | 34.04 | 1601.1 |
| 2026-12-25 | #273 | `core::core::num::NonZero<u8>::unchecked_add` | `check_nonzero_u8_unchecked_add` | yes | 34.05 | 1601.4 |
| 2026-12-25 | #273 | `core::core::num::NonZero::unchecked_add` | `check_nonzero_u64_unchecked_add` | yes | 33.9 | 1601.6 |
| 2026-12-25 | #273 | `core::core::num::NonZero::unchecked_add` | `check_nonzero_u32_unchecked_add` | yes | 34.03 | 1603.2 |
| 2026-12-25 | #273 | `core::core::num::NonZero<u16>::unchecked_add` | `check_nonzero_u16_unchecked_add` | yes | 34.26 | 1602.6 |
| 2026-12-25 | #273 | `core::core::num::NonZero::new_unchecked` | `check_nonzero_new_unchecked` | yes | 34.92 | 1601.4 |
| 2026-12-25 | #273 | `core::core::num::NonZero::from_mut_unchecked` | `check_nonzero_from_mut_unchecked` | yes | 34.31 | 1603.2 |
| 2026-12-25 | #273 | `core::core::ptr::NonNull::offset_from_unsigned` | `check_nonnull_offset_from_unsigned` | yes | 33.91 | 1602.5 |
| 2026-12-25 | #273 | `core::core::ptr::NonNull::byte_sub` | `check_nonnull_byte_sub` | yes | 33.92 | 1604.4 |
| 2026-12-25 | #273 | `core::core::ptr::NonNull::byte_add` | `check_nonnull_byte_add` | yes | 34.4 | 1602.6 |
| 2026-12-25 | #273 | `core::core::hint::assert_unchecked` | `check_hint_assert_unchecked` | yes | 34.7 | 1602.9 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
