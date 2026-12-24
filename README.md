# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 399
- **Unsafe functions covered:** 395
- **Challenges touched:** 19

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-24 | #382 | `alloc::rc::Rc::drop_slow` | `check_rc_drop_slow` | yes | 36.53 | 1601.5 |
| 2026-12-24 | #382 | `alloc::rc::Rc::copy_from_slice` | `check_rc_copy_from_slice` | yes | 40.06 | 1603.0 |
| 2026-12-24 | #656 | `core::num::NonZero::<usize>::unchecked_mul` | `check_nonzero_usize_unchecked_mul_full_domain` | yes | 62.59 | 1605.0 |
| 2026-12-24 | #656 | `core::num::NonZero::<u64>::unchecked_mul` | `check_nonzero_u64_unchecked_mul_wide_by_eight` | yes | 35.45 | 1604.2 |
| 2026-12-24 | #656 | `core::num::NonZero::<u64>::unchecked_mul` | `check_nonzero_u64_unchecked_mul_full_domain` | yes | 63.04 | 1603.6 |
| 2026-12-24 | #656 | `core::num::NonZero::<u32>::unchecked_mul` | `check_nonzero_u32_unchecked_mul_full_domain` | yes | 41.67 | 1604.6 |
| 2026-12-24 | #656 | `core::num::NonZero::<u128>::unchecked_mul` | `check_nonzero_u128_unchecked_mul_wide_by_eight` | yes | 35.13 | 1605.1 |
| 2026-12-24 | #656 | `core::num::NonZero::<isize>::unchecked_mul` | `check_nonzero_isize_unchecked_mul_wide_by_eight` | yes | 37.11 | 1606.4 |
| 2026-12-24 | #656 | `core::num::NonZero::<i64>::unchecked_mul` | `check_nonzero_i64_unchecked_mul_wide_by_eight` | yes | 35.61 | 1604.8 |
| 2026-12-24 | #656 | `core::num::NonZero::<i64>::unchecked_mul` | `check_nonzero_i64_unchecked_mul_full_domain` | yes | 52.49 | 1602.3 |
| 2026-12-24 | #656 | `core::num::NonZero::<i32>::unchecked_mul` | `check_nonzero_i32_unchecked_mul_full_domain` | yes | 43.8 | 1603.3 |
| 2026-12-24 | #656 | `core::num::NonZero::<i128>::unchecked_mul` | `check_nonzero_i128_unchecked_mul_wide_by_eight` | yes | 35.62 | 1602.7 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_store::<u8, ORD, true>` | `check_intrinsic_atomic_store_volatile_u8` | yes | 35.61 | 1607.1 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_store::<u64, ORD, true>` | `check_intrinsic_atomic_store_volatile_u64` | yes | 35.53 | 1607.4 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_store::<u16, ORD, true>` | `check_intrinsic_atomic_store_volatile_u16` | yes | 36.09 | 1608.3 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_load::<u8, ORD, true>` | `check_intrinsic_atomic_load_volatile_u8` | yes | 35.39 | 1604.7 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_load::<u64, ORD, true>` | `check_intrinsic_atomic_load_volatile_u64` | yes | 35.76 | 1601.6 |
| 2026-12-24 | #83 | `core::intrinsics::atomic_load::<u16, ORD, true>` | `check_intrinsic_atomic_load_volatile_u16` | yes | 36.08 | 1603.7 |
| 2026-12-24 | #282 | `core::ops::IndexRange::next_unchecked` | `check_index_range_next_unchecked` | yes | 35.8 | 1604.0 |
| 2026-12-24 | #282 | `core::ops::IndexRange::next_back_unchecked` | `check_index_range_next_back_unchecked` | yes | 36.07 | 1603.7 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
