# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 108
- **Unsafe functions covered:** 106
- **Challenges touched:** 13

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #284 | `alloc::vec::find_first_duplicate::find_duplicate` | `check_vec_find_duplicate` | yes | 35.28 | 1603.3 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::index::WrappedIndex::sub` | `check_vec_deque_wrapped_index_sub` | yes | 34.44 | 1601.9 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::index::WrappedIndex::add` | `check_vec_deque_wrapped_index_add` | yes | 34.73 | 1602.5 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::VecDeque::push_front_unchecked` | `check_vec_deque_push_front_unchecked` | yes | 39.09 | 1601.6 |
| 2026-12-23 | #284 | `alloc::vec::Vec::append_elements_unreserved` | `check_vec_append_elements_unreserved` | yes | 38.15 | 1602.0 |
| 2026-12-23 | #279 | `core::str::<impl str>::split_at_unchecked` | `check_str_split_at_unchecked` | yes | 34.82 | 1603.7 |
| 2026-12-23 | #279 | `core::str::<impl str>::split_at_mut_unchecked` | `check_str_split_at_mut_unchecked` | yes | 34.97 | 1602.0 |
| 2026-12-23 | #279 | `core::str::traits::<ops::Range<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_get_unchecked_mut` | yes | 35.15 | 1603.2 |
| 2026-12-23 | #61 | `alloc::string::String::extend_from_escape_default::with_spare` | `check_string_escape_with_spare` | yes | 36.41 | 1601.0 |
| 2026-12-23 | #61 | `alloc::string::String::as_mut_vec` | `check_string_as_mut_vec` | yes | 39.33 | 1600.5 |
| 2026-12-23 | #279 | `core::str::converts::from_utf8_unchecked_mut` | `check_str_from_utf8_unchecked_mut` | yes | 37.54 | 1770.9 |
| 2026-12-23 | #279 | `core::str::converts::from_utf8_unchecked` | `check_str_from_utf8_unchecked` | yes | 36.98 | 1771.7 |
| 2026-12-23 | #279 | `core::str::converts::from_raw_parts_mut` | `check_str_from_raw_parts_mut` | yes | 36.8 | 1771.8 |
| 2026-12-23 | #279 | `core::str::converts::from_raw_parts` | `check_str_from_raw_parts` | yes | 36.58 | 1771.1 |
| 2026-12-23 | #279 | `core::str::<impl str>::as_bytes_mut` | `check_str_as_bytes_mut` | yes | 34.37 | 1604.0 |
| 2026-12-23 | #279 | `core::str::<impl str>::as_ascii_unchecked` | `check_str_as_ascii_unchecked` | yes | 60.89 | 1827.6 |
| 2026-12-23 | #281 | `core::slice::index::<usize as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_usize_get_unchecked_mut` | yes | 37.57 | 1774.8 |
| 2026-12-23 | #281 | `core::slice::index::<usize as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_usize_get_unchecked` | yes | 36.92 | 1776.2 |
| 2026-12-23 | #281 | `core::slice::index::<Range<usize> as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_get_unchecked_mut` | yes | 35.45 | 1608.9 |
| 2026-12-23 | #281 | `core::slice::index::<Range<usize> as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_get_unchecked` | yes | 35.12 | 1606.8 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
