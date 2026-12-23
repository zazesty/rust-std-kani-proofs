# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 248
- **Unsafe functions covered:** 246
- **Challenges touched:** 14

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #280 | `core::<usize as iter::Step>::forward_unchecked` | `check_usize_step_forward_unchecked` | yes | 35.23 | 1604.5 |
| 2026-12-23 | #280 | `core::<usize as iter::Step>::backward_unchecked` | `check_usize_step_backward_unchecked` | yes | 35.04 | 1605.2 |
| 2026-12-23 | #280 | `core::<u8 as iter::Step>::forward_unchecked` | `check_u8_step_forward_unchecked` | yes | 35.09 | 1610.4 |
| 2026-12-23 | #280 | `core::<u8 as iter::Step>::backward_unchecked` | `check_u8_step_backward_unchecked` | yes | 35.29 | 1603.1 |
| 2026-12-23 | #279 | `core::<ops::RangeToInclusive<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_to_inclusive_get_unchecked_mut` | yes | 37.82 | 1777.8 |
| 2026-12-23 | #279 | `core::<ops::RangeToInclusive<usize> as SliceIndex<str>>::get_unchecked` | `check_str_range_to_inclusive_get_unchecked` | yes | 36.64 | 1773.4 |
| 2026-12-23 | #279 | `core::<ops::RangeTo<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_to_get_unchecked_mut` | yes | 36.58 | 1775.7 |
| 2026-12-23 | #279 | `core::<ops::RangeTo<usize> as SliceIndex<str>>::get_unchecked` | `check_str_range_to_get_unchecked` | yes | 38.78 | 1775.5 |
| 2026-12-23 | #279 | `core::<ops::Range<usize> as SliceIndex<str>>::get_unchecked` | `check_str_range_get_unchecked` | yes | 37.11 | 1774.2 |
| 2026-12-23 | #279 | `core::<ops::RangeFull as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_full_get_unchecked_mut` | yes | 38.03 | 1773.9 |
| 2026-12-23 | #279 | `core::<ops::RangeFull as SliceIndex<str>>::get_unchecked` | `check_str_range_full_get_unchecked` | yes | 37.29 | 1772.3 |
| 2026-12-23 | #279 | `core::<ops::RangeFrom<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_from_get_unchecked_mut` | yes | 37.67 | 1776.0 |
| 2026-12-23 | #279 | `core::<ops::RangeFrom<usize> as SliceIndex<str>>::get_unchecked` | `check_str_range_from_get_unchecked` | yes | 38.41 | 1771.1 |
| 2026-12-23 | #279 | `core::<range::RangeToInclusive<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_new_range_to_inclusive_get_unchecked_mut` | yes | 37.78 | 1777.8 |
| 2026-12-23 | #279 | `core::<range::RangeToInclusive<usize> as SliceIndex<str>>::get_unchecked` | `check_str_new_range_to_inclusive_get_unchecked` | yes | 37.56 | 1773.9 |
| 2026-12-23 | #279 | `core::<range::RangeInclusive<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_new_range_inclusive_get_unchecked_mut` | yes | 37.78 | 1776.3 |
| 2026-12-23 | #279 | `core::<range::RangeInclusive<usize> as SliceIndex<str>>::get_unchecked` | `check_str_new_range_inclusive_get_unchecked` | yes | 38.36 | 1773.3 |
| 2026-12-23 | #279 | `core::<range::Range<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_new_range_get_unchecked_mut` | yes | 38.41 | 1773.0 |
| 2026-12-23 | #279 | `core::<range::Range<usize> as SliceIndex<str>>::get_unchecked` | `check_str_new_range_get_unchecked` | yes | 37.05 | 1779.3 |
| 2026-12-23 | #279 | `core::<range::RangeFrom<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_new_range_from_get_unchecked_mut` | yes | 37.5 | 1774.2 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
