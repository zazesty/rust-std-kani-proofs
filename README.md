# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 139
- **Unsafe functions covered:** 137
- **Challenges touched:** 14

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-22 | #382 | `alloc::rc::UniqueRc::from_raw_with_allocator` | `check_unique_rc_from_raw_with_allocator` | yes | 35.6 | 1604.1 |
| 2026-12-22 | #382 | `alloc::rc::UniqueRc::from_inner_in` | `check_unique_rc_from_inner_in` | yes | 36.4 | 1603.9 |
| 2026-12-22 | #382 | `alloc::rc::UniqueRc<MaybeUninit<T>, A>::assume_init` | `check_unique_rc_assume_init` | yes | 35.42 | 1600.2 |
| 2026-12-22 | #279 | `core::str::<impl str>::slice_unchecked` | `check_str_slice_unchecked` | yes | 36.88 | 1771.7 |
| 2026-12-22 | #279 | `core::str::<impl str>::slice_mut_unchecked` | `check_str_slice_mut_unchecked` | yes | 37.74 | 1776.8 |
| 2026-12-22 | #279 | `core::str::traits::<ops::RangeInclusive<usize> as SliceIndex<str>>::get_unchecked_mut` | `check_str_range_inclusive_get_unchecked_mut` | yes | 37.58 | 1779.5 |
| 2026-12-22 | #279 | `core::str::traits::<ops::RangeInclusive<usize> as SliceIndex<str>>::get_unchecked` | `check_str_range_inclusive_get_unchecked` | yes | 37.25 | 1773.0 |
| 2026-12-22 | #279 | `core::str::<impl str>::get_unchecked_mut` | `check_str_get_unchecked_mut_suffix` | yes | 37.49 | 1777.2 |
| 2026-12-22 | #279 | `core::str::<impl str>::get_unchecked` | `check_str_get_unchecked_inclusive` | yes | 38.62 | 1768.3 |
| 2026-12-22 | #382 | `alloc::rc::UniqueRcUninit::into_rc` | `check_rc_uninit_into_rc` | yes | 35.8 | 1600.7 |
| 2026-12-22 | #382 | `alloc::rc::Rc::try_allocate_for_layout` | `check_rc_try_allocate_for_layout` | yes | 36.61 | 1602.2 |
| 2026-12-22 | #382 | `alloc::rc::Rc::strong_count_from_raw` | `check_rc_strong_count_from_raw` | yes | 35.87 | 1602.5 |
| 2026-12-22 | #382 | `alloc::rc::Rc::allocate_for_ptr_in` | `check_rc_allocate_for_ptr_in` | yes | 40.72 | 1602.2 |
| 2026-12-22 | #282 | `core::ptr::<impl *mut [T]>::split_at_mut_unchecked` | `check_raw_slice_split_at_mut_unchecked` | yes | 35.7 | 1610.8 |
| 2026-12-22 | #282 | `core::ptr::<impl *mut [T]>::split_at_mut` | `check_raw_slice_split_at_mut` | yes | 36.35 | 1606.9 |
| 2026-12-22 | #282 | `core::ptr::<impl *mut [T]>::get_unchecked_mut` | `check_raw_slice_get_unchecked_mut` | yes | 35.87 | 1606.6 |
| 2026-12-22 | #281 | `core::ptr::<impl *const [T]>::get_unchecked` | `check_raw_slice_get_unchecked` | yes | 35.84 | 1606.3 |
| 2026-12-22 | #281 | `core::ptr::<impl *mut [T]>::as_uninit_slice_mut` | `check_raw_slice_as_uninit_slice_mut` | yes | 34.88 | 1605.3 |
| 2026-12-22 | #281 | `core::ptr::<impl *const [T]>::as_uninit_slice` | `check_raw_slice_as_uninit_slice` | yes | 35.9 | 1606.5 |
| 2026-12-22 | #16 | `core::ptr::write_volatile` | `check_ptr_write_volatile` | yes | 36.35 | 1601.2 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
