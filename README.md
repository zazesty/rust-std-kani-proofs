# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 284
- **Unsafe functions covered:** 282
- **Challenges touched:** 14

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #383 | `alloc::sync::UniqueArc::from_raw_with_allocator` | `check_unique_arc_from_raw_with_allocator` | yes | 37.4 | 1601.3 |
| 2026-12-23 | #383 | `alloc::sync::UniqueArc::from_inner_in` | `check_unique_arc_from_inner_in` | yes | 36.67 | 1604.0 |
| 2026-12-23 | #280 | `core::<u32 as iter::Step>::forward_unchecked` | `check_u32_step_forward_unchecked` | yes | 35.2 | 1607.9 |
| 2026-12-23 | #280 | `core::<u32 as iter::Step>::backward_unchecked` | `check_u32_step_backward_unchecked` | yes | 35.78 | 1613.9 |
| 2026-12-23 | #280 | `core::<u16 as iter::Step>::forward_unchecked` | `check_u16_step_forward_unchecked` | yes | 35.0 | 1605.8 |
| 2026-12-23 | #280 | `core::<u16 as iter::Step>::backward_unchecked` | `check_u16_step_backward_unchecked` | yes | 34.67 | 1605.9 |
| 2026-12-23 | #280 | `core::<u128 as iter::Step>::forward_unchecked` | `check_u128_step_forward_unchecked` | yes | 34.73 | 1602.8 |
| 2026-12-23 | #280 | `core::<u128 as iter::Step>::backward_unchecked` | `check_u128_step_backward_unchecked` | yes | 34.46 | 1606.7 |
| 2026-12-23 | #382 | `alloc::rc::Rc::from_ptr` | `check_rc_from_ptr` | yes | 35.55 | 1599.2 |
| 2026-12-23 | #382 | `alloc::rc::Rc::from_inner` | `check_rc_from_inner` | yes | 35.69 | 1607.2 |
| 2026-12-23 | #382 | `alloc::rc::Rc::allocate_for_slice_in` | `check_rc_allocate_for_slice_in` | yes | 47.82 | 1599.6 |
| 2026-12-23 | #382 | `alloc::rc::Rc::allocate_for_slice` | `check_rc_allocate_for_slice` | yes | 49.89 | 1602.9 |
| 2026-12-23 | #280 | `core::<NonZero<u16> as iter::Step>::forward_unchecked` | `check_nonzero_u16_step_forward_unchecked` | yes | 34.35 | 1603.2 |
| 2026-12-23 | #280 | `core::<NonZero<u16> as iter::Step>::backward_unchecked` | `check_nonzero_u16_step_backward_unchecked` | yes | 34.64 | 1603.4 |
| 2026-12-23 | #16 | `core::<*mut u32>::offset_from_unsigned` | `check_mut_ptr_offset_from_unsigned` | yes | 35.96 | 1604.4 |
| 2026-12-23 | #16 | `core::<*mut [u32]>::byte_offset_from_unsigned` | `check_mut_ptr_byte_offset_from_unsigned` | yes | 34.91 | 1604.1 |
| 2026-12-23 | #280 | `core::<isize as iter::Step>::forward_unchecked` | `check_isize_step_forward_unchecked` | yes | 34.64 | 1606.7 |
| 2026-12-23 | #280 | `core::<isize as iter::Step>::backward_unchecked` | `check_isize_step_backward_unchecked` | yes | 34.38 | 1606.1 |
| 2026-12-23 | #83 | `core::intrinsics::atomic_store::<*mut u16, ORD, true>` | `check_intrinsic_atomic_store_volatile_ptr` | yes | 33.91 | 1604.6 |
| 2026-12-23 | #83 | `core::intrinsics::atomic_load::<*mut u16, ORD, true>` | `check_intrinsic_atomic_load_volatile_ptr` | yes | 33.56 | 1603.1 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
