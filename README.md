# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 365
- **Unsafe functions covered:** 363
- **Challenges touched:** 16

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6, C7, C8, C9, C10, C11) as Extend<(T0, T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11)>>::extend_one_unchecked` | `check_iter_extend_twelve_tuple_unchecked` | yes | 33.99 | 1608.3 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6, C7, C8) as Extend<(T0, T1, T2, T3, T4, T5, T6, T7, T8)>>::extend_one_unchecked` | `check_iter_extend_tuple_9_unchecked` | yes | 35.09 | 1608.1 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6, C7) as Extend<(T0, T1, T2, T3, T4, T5, T6, T7)>>::extend_one_unchecked` | `check_iter_extend_tuple_8_unchecked` | yes | 33.29 | 1608.3 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6) as Extend<(T0, T1, T2, T3, T4, T5, T6)>>::extend_one_unchecked` | `check_iter_extend_tuple_7_unchecked` | yes | 33.37 | 1606.1 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5) as Extend<(T0, T1, T2, T3, T4, T5)>>::extend_one_unchecked` | `check_iter_extend_tuple_6_unchecked` | yes | 34.29 | 1605.2 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4) as Extend<(T0, T1, T2, T3, T4)>>::extend_one_unchecked` | `check_iter_extend_tuple_5_unchecked` | yes | 34.59 | 1604.5 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3) as Extend<(T0, T1, T2, T3)>>::extend_one_unchecked` | `check_iter_extend_tuple_4_unchecked` | yes | 34.35 | 1603.2 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6, C7, C8, C9, C10) as Extend<(T0, T1, T2, T3, T4, T5, T6, T7, T8, T9, T10)>>::extend_one_unchecked` | `check_iter_extend_tuple_11_unchecked` | yes | 33.45 | 1609.1 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2, C3, C4, C5, C6, C7, C8, C9) as Extend<(T0, T1, T2, T3, T4, T5, T6, T7, T8, T9)>>::extend_one_unchecked` | `check_iter_extend_tuple_10_unchecked` | yes | 33.61 | 1608.8 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C0, C1, C2) as Extend<(T0, T1, T2)>>::extend_one_unchecked` | `check_iter_extend_triple_unchecked` | yes | 33.52 | 1605.8 |
| 2026-12-23 | #280 | `core::iter::traits::collect::Extend::extend_one_unchecked` | `check_iter_extend_default_unchecked` | yes | 34.07 | 1604.4 |
| 2026-12-23 | #771 | `alloc::ffi::CString::_from_vec_with_nul_unchecked` | `check_cstring_internal_from_vec_with_nul_unchecked` | yes | 39.83 | 1604.6 |
| 2026-12-23 | #771 | `alloc::ffi::CString::_from_vec_unchecked` | `check_cstring_internal_from_vec_unchecked` | yes | 42.82 | 1600.5 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<ValMut, Leaf>, Edge>::next_unchecked` | `check_btree_leaf_handle_valmut_next_unchecked` | yes | 35.03 | 1604.8 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<ValMut, Leaf>, Edge>::next_back_unchecked` | `check_btree_leaf_handle_valmut_next_back_unchecked` | yes | 34.15 | 1603.0 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<Immut, Leaf>, Edge>::next_unchecked` | `check_btree_leaf_handle_immut_next_unchecked` | yes | 34.37 | 1604.2 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<Immut, Leaf>, Edge>::next_back_unchecked` | `check_btree_leaf_handle_immut_next_back_unchecked` | yes | 36.35 | 1606.0 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<Dying, Leaf>, Edge>::deallocating_next_unchecked` | `check_btree_leaf_handle_deallocating_next_unchecked` | yes | 48.09 | 1759.7 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::Handle<NodeRef<Dying, Leaf>, Edge>::deallocating_next_back_unchecked` | `check_btree_leaf_handle_deallocating_next_back_unchecked` | yes | 52.81 | 2056.1 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::LazyLeafRange<Immut>::next_unchecked` | `check_btree_lazy_immut_next_unchecked` | yes | 36.35 | 1600.4 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
