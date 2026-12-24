# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 429
- **Unsafe functions covered:** 425
- **Challenges touched:** 20

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-24 | #284 | `alloc::vec::Vec::split_at_spare_mut_with_len` | `check_vec_split_at_spare_mut_with_len` | yes | 33.96 | 1601.9 |
| 2026-12-24 | #284 | `alloc::vec::Vec::set_len` | `check_vec_set_len` | yes | 33.76 | 1598.9 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_raw_parts_in` | `check_vec_from_raw_parts_in` | yes | 33.82 | 1603.7 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_raw_parts` | `check_vec_from_raw_parts` | yes | 34.17 | 1603.0 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_parts_in` | `check_vec_from_parts_in` | yes | 33.82 | 1602.7 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_parts` | `check_vec_from_parts` | yes | 33.93 | 1600.6 |
| 2026-12-24 | #286 | `alloc::collections::vec_deque::VecDeque::push_unchecked` | `check_vec_deque_push_unchecked` | yes | 36.41 | 1603.2 |
| 2026-12-24 | #286 | `alloc::collections::vec_deque::VecDeque::buffer_write` | `check_vec_deque_buffer_write` | yes | 35.86 | 1602.3 |
| 2026-12-24 | #286 | `alloc::collections::vec_deque::VecDeque::buffer_read` | `check_vec_deque_buffer_read` | yes | 35.84 | 1600.5 |
| 2026-12-24 | #286 | `alloc::collections::vec_deque::VecDeque::buffer_range` | `check_vec_deque_buffer_range` | yes | 37.0 | 1602.1 |
| 2026-12-24 | #284 | `alloc::vec::Vec::append_elements` | `check_vec_append_elements` | yes | 36.92 | 1601.4 |
| 2026-12-24 | #61 | `alloc::string::String::from_utf8_unchecked` | `check_string_from_utf8_unchecked` | yes | 35.32 | 1600.7 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::swap_unchecked` | `check_slice_swap_unchecked` | yes | 35.54 | 1781.4 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::split_at_mut_unchecked` | `check_slice_split_at_mut_unchecked` | yes | 34.98 | 1777.5 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::get_unchecked_mut` | `check_slice_get_unchecked_mut` | yes | 34.81 | 1771.5 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::get_unchecked` | `check_slice_get_unchecked` | yes | 35.15 | 1773.6 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::get_disjoint_unchecked_mut` | `check_slice_get_disjoint_unchecked_mut` | yes | 35.9 | 1780.3 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::as_chunks_unchecked_mut` | `check_slice_as_chunks_unchecked_mut` | yes | 34.7 | 1774.0 |
| 2026-12-24 | #281 | `core::slice::<impl [T]>::as_chunks_unchecked` | `check_slice_as_chunks_unchecked` | yes | 34.85 | 1774.3 |
| 2026-12-24 | #771 | `alloc::ffi::c_str::CString::from_vec_with_nul_unchecked` | `check_cstring_from_vec_with_nul_unchecked` | yes | 38.0 | 1600.0 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
