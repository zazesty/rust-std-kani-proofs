# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 325
- **Unsafe functions covered:** 323
- **Challenges touched:** 15

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #286 | `alloc::collections::VecDeque::copy_slice_reversed::copy_nonoverlapping_reversed` | `check_vec_deque_copy_nonoverlapping_reversed` | yes | 45.02 | 1602.0 |
| 2026-12-23 | #280 | `core::<u64 as iter::Step>::forward_unchecked` | `check_u64_step_forward_unchecked` | yes | 32.73 | 1605.9 |
| 2026-12-23 | #280 | `core::<u64 as iter::Step>::backward_unchecked` | `check_u64_step_backward_unchecked` | yes | 32.83 | 1605.9 |
| 2026-12-23 | #279 | `core::str::from_utf8_unchecked_mut` | `check_str_inherent_from_utf8_unchecked_mut` | yes | 60.49 | 2867.9 |
| 2026-12-23 | #279 | `core::str::from_utf8_unchecked` | `check_str_inherent_from_utf8_unchecked` | yes | 58.25 | 2832.8 |
| 2026-12-23 | #382 | `alloc::alloc::rc::Rc::allocate_for_layout` | `check_rc_allocate_for_layout` | yes | 40.69 | 1602.1 |
| 2026-12-23 | #16 | `core::ptr::swap_nonoverlapping_bytes::swap_nonoverlapping_short` | `check_ptr_swap_nonoverlapping_short` | yes | 35.77 | 1606.3 |
| 2026-12-23 | #16 | `core::core::ptr::swap_nonoverlapping_bytes::swap_nonoverlapping_chunks` | `check_ptr_swap_nonoverlapping_chunks` | yes | 38.63 | 1663.1 |
| 2026-12-23 | #281 | `core::core::ptr::align_offset::mod_inv` | `check_ptr_align_offset_mod_inv` | yes | 34.68 | 1604.5 |
| 2026-12-23 | #280 | `core::<NonZero<usize> as iter::Step>::forward_unchecked` | `check_nonzero_usize_step_forward_unchecked` | yes | 32.48 | 1601.9 |
| 2026-12-23 | #280 | `core::<NonZero<usize> as iter::Step>::backward_unchecked` | `check_nonzero_usize_step_backward_unchecked` | yes | 32.9 | 1601.8 |
| 2026-12-23 | #280 | `core::<NonZero<u64> as iter::Step>::forward_unchecked` | `check_nonzero_u64_step_forward_unchecked` | yes | 32.71 | 1603.9 |
| 2026-12-23 | #280 | `core::<NonZero<u64> as iter::Step>::backward_unchecked` | `check_nonzero_u64_step_backward_unchecked` | yes | 35.52 | 1602.1 |
| 2026-12-23 | #280 | `core::<NonZero<u32> as iter::Step>::forward_unchecked` | `check_nonzero_u32_step_forward_unchecked` | yes | 32.73 | 1604.6 |
| 2026-12-23 | #280 | `core::<NonZero<u32> as iter::Step>::backward_unchecked` | `check_nonzero_u32_step_backward_unchecked` | yes | 32.55 | 1603.2 |
| 2026-12-23 | #280 | `core::<NonZero<u128> as iter::Step>::forward_unchecked` | `check_nonzero_u128_step_forward_unchecked` | yes | 32.81 | 1603.4 |
| 2026-12-23 | #280 | `core::<NonZero<u128> as iter::Step>::backward_unchecked` | `check_nonzero_u128_step_backward_unchecked` | yes | 32.66 | 1601.4 |
| 2026-12-23 | #280 | `core::core::range::RangeIter::__iterator_get_unchecked` | `check_new_range_iterator_get_unchecked` | yes | 35.2 | 1606.4 |
| 2026-12-23 | #77 | `core::<[MaybeUninit<T>]>::assume_init_ref` | `check_maybe_uninit_slice_assume_init_ref` | yes | 36.49 | 1822.3 |
| 2026-12-23 | #280 | `core::<[MaybeUninit<T>]>::assume_init_mut` | `check_maybe_uninit_slice_assume_init_mut` | yes | 36.92 | 1824.0 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
