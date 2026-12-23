# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 73
- **Unsafe functions covered:** 71
- **Challenges touched:** 11

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #279 | `core::core::str::iter::Bytes::__iterator_get_unchecked` | `check_str_bytes_iter_get_unchecked` | yes | 36.35 | 1774.3 |
| 2026-12-23 | #280 | `core::iter::Zip::as_inner` | `check_zip_as_inner` | yes | 36.48 | 1777.2 |
| 2026-12-23 | #285 | `alloc::vec::IntoIter::as_inner` | `check_vec_into_iter_as_inner` | yes | 50.87 | 1792.3 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::Drain::move_tail` | `check_vec_deque_splice_move_tail` | yes | 40.69 | 1602.4 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::Drain::fill` | `check_vec_deque_splice_fill` | yes | 69.84 | 1600.7 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::spec_extend::prepend_reversed` | `check_vec_deque_prepend_reversed` | yes | 66.08 | 1600.6 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::spec_extend::prepend` | `check_vec_deque_prepend` | yes | 50.77 | 1604.4 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::IterMut::__iterator_get_unchecked` | `check_vec_deque_iter_mut_get_unchecked` | yes | 36.77 | 1600.9 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::Iter::__iterator_get_unchecked` | `check_vec_deque_iter_get_unchecked` | yes | 36.28 | 1602.7 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::Drain::new` | `check_vec_deque_drain_new` | yes | 61.06 | 1601.7 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::Drain::as_slices` | `check_vec_deque_drain_as_slices` | yes | 60.25 | 1601.2 |
| 2026-12-23 | #280 | `core::iter::TakeWhile::as_inner` | `check_take_while_as_inner` | yes | 36.82 | 1774.3 |
| 2026-12-23 | #280 | `core::iter::Take::as_inner` | `check_take_as_inner` | yes | 36.18 | 1776.0 |
| 2026-12-23 | #279 | `core::str::validations::next_code_point_reverse` | `check_str_next_code_point_reverse` | yes | 36.42 | 1789.1 |
| 2026-12-23 | #279 | `core::str::validations::next_code_point` | `check_str_next_code_point` | yes | 44.83 | 1787.8 |
| 2026-12-23 | #280 | `core::iter::SkipWhile::as_inner` | `check_skip_while_as_inner` | yes | 36.65 | 1775.9 |
| 2026-12-23 | #280 | `core::iter::Skip::as_inner` | `check_skip_as_inner` | yes | 37.24 | 1776.3 |
| 2026-12-23 | #280 | `core::iter::Scan::as_inner` | `check_scan_as_inner` | yes | 38.97 | 1775.5 |
| 2026-12-23 | #280 | `core::iter::MapWhile::as_inner` | `check_map_while_as_inner` | yes | 36.4 | 1776.7 |
| 2026-12-23 | #280 | `core::iter::Map::as_inner` | `check_map_as_inner` | yes | 35.62 | 1774.5 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
