# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 443
- **Unsafe functions covered:** 439
- **Challenges touched:** 22

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-25 | #773 | `core::core::slice::rotate::ptr_rotate_gcd` | `check_slice_rotate_ptr_rotate_gcd` | yes | 110.06 | 2617.9 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_ref_unchecked` | `check_mut_ptr_as_ref_unchecked` | yes | 32.17 | 1604.3 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_ref` | `check_mut_ptr_as_ref` | yes | 32.33 | 1601.6 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_mut_unchecked` | `check_mut_ptr_as_mut_unchecked` | yes | 32.17 | 1602.7 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_mut` | `check_mut_ptr_as_mut` | yes | 32.32 | 1602.6 |
| 2026-12-25 | #755 | `core::core::mem::zeroed` | `check_mem_zeroed` | yes | 32.47 | 1602.6 |
| 2026-12-25 | #755 | `core::core::mem::transmute_copy` | `check_mem_transmute_copy` | yes | 32.32 | 1601.8 |
| 2026-12-25 | #755 | `core::core::mem::conjure_zst` | `check_mem_conjure_zst` | yes | 33.33 | 1623.3 |
| 2026-12-25 | #755 | `core::core::mem::align_of_val_raw` | `check_mem_align_of_val_raw` | yes | 32.29 | 1602.8 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const [T]>::as_uninit_slice` | `check_const_ptr_as_uninit_slice` | yes | 32.23 | 1604.8 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const T>::as_uninit_ref` | `check_const_ptr_as_uninit_ref` | yes | 32.37 | 1605.2 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const T>::as_ref_unchecked` | `check_const_ptr_as_ref_unchecked` | yes | 32.27 | 1602.7 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const T>::as_ref` | `check_const_ptr_as_ref` | yes | 32.3 | 1600.2 |
| 2026-12-25 | #755 | `alloc::alloc::boxed::<impl Allocator for Box<A>>::deallocate` | `check_box_allocator_deallocate` | yes | 33.89 | 1602.1 |
| 2026-12-24 | #284 | `alloc::vec::Vec::split_at_spare_mut_with_len` | `check_vec_split_at_spare_mut_with_len` | yes | 33.96 | 1601.9 |
| 2026-12-24 | #284 | `alloc::vec::Vec::set_len` | `check_vec_set_len` | yes | 33.76 | 1598.9 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_raw_parts_in` | `check_vec_from_raw_parts_in` | yes | 33.82 | 1603.7 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_raw_parts` | `check_vec_from_raw_parts` | yes | 34.17 | 1603.0 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_parts_in` | `check_vec_from_parts_in` | yes | 33.82 | 1602.7 |
| 2026-12-24 | #284 | `alloc::vec::Vec::from_parts` | `check_vec_from_parts` | yes | 33.93 | 1600.6 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
