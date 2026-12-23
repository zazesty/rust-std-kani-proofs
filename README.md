# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 41
- **Unsafe functions covered:** 39
- **Challenges touched:** 9

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-22 | #284 | `alloc::vec::Vec::try_append_elements` | `check_vec_try_append_elements` | yes | 67.57 | 2535.5 |
| 2026-12-23 | #284 | `alloc::vec::<Vec<T> as Extend<&T>>::extend_one_unchecked` | `check_vec_extend_ref_one_unchecked` | yes | 41.35 | 1603.5 |
| 2026-12-22 | #284 | `alloc::vec::<Vec<T> as Extend<T>>::extend_one_unchecked` | `check_vec_extend_one_unchecked` | yes | 42.55 | 1602.1 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::VecDeque::spec_prepend_from_within` | `check_vec_deque_spec_prepend_from_within` | yes | 77.13 | 1600.4 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::VecDeque::spec_prepend_from_within` | `check_vec_deque_spec_prepend_copy_from_within` | yes | 57.52 | 1603.1 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::VecDeque::spec_extend_from_within` | `check_vec_deque_spec_extend_from_within` | yes | 61.87 | 1602.4 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::VecDeque::spec_extend_from_within` | `check_vec_deque_spec_extend_clone_from_within` | yes | 69.54 | 1601.8 |
| 2026-12-22 | #286 | `alloc::collections::vec_deque::VecDeque::nonoverlapping_ranges` | `check_vec_deque_nonoverlapping_ranges` | yes | 41.81 | 1601.1 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::<VecDeque<T> as Extend<&T>>::extend_one_unchecked` | `check_vec_deque_extend_ref_one_unchecked` | yes | 40.45 | 1599.2 |
| 2026-12-23 | #286 | `alloc::collections::vec_deque::<VecDeque<T> as Extend<T>>::extend_one_unchecked` | `check_vec_deque_extend_one_unchecked` | yes | 40.6 | 1602.1 |
| 2026-12-22 | #286 | `alloc::collections::vec_deque::VecDeque::copy_slice_reversed` | `check_vec_deque_copy_slice_reversed` | yes | 46.59 | 1602.4 |
| 2026-12-23 | #280 | `core::iter::adapters::Peekable::as_inner` | `check_peekable_as_inner` | yes | 39.95 | 1778.1 |
| 2026-12-23 | #16 | `core::intrinsics::slice_get_unchecked` | `check_intrinsic_slice_get_unchecked` | yes | 36.71 | 1606.0 |
| 2026-12-23 | #280 | `core::iter::adapters::Fuse::as_inner` | `check_fuse_as_inner` | yes | 41.05 | 1773.9 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicUsize::store_volatile` | `check_atomic_usize_store_volatile` | yes | 35.37 | 1601.2 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicUsize::load_volatile` | `check_atomic_usize_load_volatile` | yes | 34.37 | 1605.3 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicU8::store_volatile` | `check_atomic_u8_store_volatile` | yes | 34.58 | 1601.5 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicU8::load_volatile` | `check_atomic_u8_load_volatile` | yes | 35.31 | 1601.8 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicU64::store_volatile` | `check_atomic_u64_store_volatile` | yes | 35.66 | 1603.2 |
| 2026-12-23 | #83 | `core::sync::atomic::AtomicU64::load_volatile` | `check_atomic_u64_load_volatile` | yes | 35.92 | 1605.6 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
