# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 466
- **Unsafe functions covered:** 462
- **Challenges touched:** 22

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-25 | #755 | `core::core::cell::UnsafeCell::replace` | `check_unsafe_cell_replace` | yes | 34.75 | 1604.9 |
| 2026-12-25 | #755 | `core::core::cell::UnsafeCell::as_ref_unchecked` | `check_unsafe_cell_as_ref_unchecked` | yes | 34.11 | 1603.1 |
| 2026-12-25 | #755 | `core::core::cell::UnsafeCell::as_mut_unchecked` | `check_unsafe_cell_as_mut_unchecked` | yes | 34.26 | 1601.7 |
| 2026-12-25 | #755 | `core::core::num::<impl u8>::as_ascii_unchecked` | `check_u8_as_ascii_unchecked` | yes | 35.14 | 1605.0 |
| 2026-12-25 | #755 | `core::core::cell::RefCell::try_borrow_unguarded` | `check_ref_cell_try_borrow_unguarded` | yes | 35.11 | 1641.0 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::sub` | `check_mut_ptr_sub` | yes | 34.16 | 1603.1 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut [T]>::split_at_mut_unchecked` | `check_mut_ptr_split_at_mut_unchecked` | yes | 34.78 | 1602.8 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut [T]>::split_at_mut` | `check_mut_ptr_split_at_mut` | yes | 34.74 | 1604.0 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut [T]>::get_unchecked_mut` | `check_mut_ptr_get_unchecked_mut` | yes | 34.66 | 1603.2 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::byte_sub` | `check_mut_ptr_byte_sub` | yes | 35.51 | 1601.9 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::byte_add` | `check_mut_ptr_byte_add` | yes | 34.71 | 1602.8 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut [T]>::as_uninit_slice_mut` | `check_mut_ptr_as_uninit_slice_mut` | yes | 34.44 | 1602.5 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut [T]>::as_uninit_slice` | `check_mut_ptr_as_uninit_slice` | yes | 34.54 | 1605.5 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_uninit_ref` | `check_mut_ptr_as_uninit_ref` | yes | 47.49 | 1603.8 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::as_uninit_mut` | `check_mut_ptr_as_uninit_mut` | yes | 35.33 | 1602.2 |
| 2026-12-25 | #755 | `core::core::ptr::mut_ptr::<impl *mut T>::add` | `check_mut_ptr_add` | yes | 33.88 | 1602.9 |
| 2026-12-25 | #755 | `core::core::mem::manually_drop::ManuallyDrop::take` | `check_manually_drop_take` | yes | 34.74 | 1606.6 |
| 2026-12-25 | #755 | `core::core::mem::manually_drop::ManuallyDrop::drop` | `check_manually_drop_drop` | yes | 34.36 | 1603.2 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const T>::sub` | `check_const_ptr_sub` | yes | 34.44 | 1602.3 |
| 2026-12-25 | #755 | `core::core::ptr::const_ptr::<impl *const [T]>::get_unchecked` | `check_const_ptr_get_unchecked` | yes | 34.86 | 1603.6 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
