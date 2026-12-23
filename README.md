# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 208
- **Unsafe functions covered:** 206
- **Challenges touched:** 14

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #285 | `alloc::<core::ops::Range<usize> as alloc::vec::in_place_collect::SpecInPlaceCollect<usize, core::ops::Range<usize>>>::collect_in_place` | `check_vec_collect_in_place_trusted_random_access` | yes | 36.79 | 1603.0 |
| 2026-12-23 | #285 | `alloc::<I as alloc::vec::in_place_collect::SpecInPlaceCollect<T, I>>::collect_in_place` | `check_vec_collect_in_place_default` | yes | 37.42 | 1601.8 |
| 2026-12-23 | #281 | `core::core::slice::index::get_offset_len_noubcheck` | `check_slice_offset_len_noubcheck` | yes | 36.26 | 1602.9 |
| 2026-12-23 | #281 | `core::core::slice::index::get_offset_len_mut_noubcheck` | `check_slice_offset_len_mut_noubcheck` | yes | 42.58 | 1604.4 |
| 2026-12-23 | #281 | `core::core::slice::cmp::<A as SlicePartialEq<B>>::equal_same_length (default)` | `check_slice_equal_same_length_elementwise` | yes | 38.09 | 1650.8 |
| 2026-12-23 | #382 | `alloc::<alloc::rc::Rc<T, A> as core::alloc::Allocator>::shrink` | `check_rc_allocator_shrink` | yes | 34.95 | 1603.5 |
| 2026-12-23 | #382 | `alloc::<alloc::rc::Rc<T, A> as core::alloc::Allocator>::grow_zeroed` | `check_rc_allocator_grow_zeroed` | yes | 34.7 | 1602.5 |
| 2026-12-23 | #382 | `alloc::<alloc::rc::Rc<T, A> as core::alloc::Allocator>::grow` | `check_rc_allocator_grow` | yes | 35.64 | 1603.8 |
| 2026-12-23 | #382 | `alloc::<alloc::rc::Rc<T, A> as core::alloc::Allocator>::deallocate` | `check_rc_allocator_deallocate` | yes | 35.89 | 1606.4 |
| 2026-12-23 | #280 | `core::core::ops::Range<I>::__iterator_get_unchecked` | `check_range_iterator_get_unchecked` | yes | 32.72 | 1605.9 |
| 2026-12-23 | #16 | `core::<*mut T>::write_volatile` | `check_mut_ptr_write_volatile` | yes | 33.22 | 1606.0 |
| 2026-12-23 | #16 | `core::<*mut T>::write_unaligned` | `check_mut_ptr_write_unaligned` | yes | 33.15 | 1603.8 |
| 2026-12-23 | #16 | `core::<*mut T>::write_bytes` | `check_mut_ptr_write_bytes` | yes | 33.55 | 1605.0 |
| 2026-12-23 | #16 | `core::<*mut T>::write` | `check_mut_ptr_write` | yes | 33.59 | 1608.2 |
| 2026-12-23 | #16 | `core::<*mut T>::swap` | `check_mut_ptr_swap` | yes | 33.75 | 1608.7 |
| 2026-12-23 | #16 | `core::<*mut T>::replace` | `check_mut_ptr_replace` | yes | 33.39 | 1605.4 |
| 2026-12-23 | #16 | `core::<*mut T>::read_volatile` | `check_mut_ptr_read_volatile` | yes | 33.71 | 1606.5 |
| 2026-12-23 | #16 | `core::<*mut T>::read_unaligned` | `check_mut_ptr_read_unaligned` | yes | 32.87 | 1602.3 |
| 2026-12-23 | #16 | `core::<*mut T>::read` | `check_mut_ptr_read` | yes | 32.97 | 1608.1 |
| 2026-12-23 | #16 | `core::<*mut T>::drop_in_place` | `check_mut_ptr_drop_in_place` | yes | 36.76 | 1602.2 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
