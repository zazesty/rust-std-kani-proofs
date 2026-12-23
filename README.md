# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 344
- **Unsafe functions covered:** 342
- **Challenges touched:** 15

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #16 | `core::ptr::drop_glue` | `check_ptr_drop_glue` | yes | 46.75 | 1602.1 |
| 2026-12-23 | #16 | `core::ptr::NonNull::byte_offset_from_unsigned` | `check_nonnull_byte_offset_from_unsigned` | yes | 46.66 | 1604.2 |
| 2026-12-23 | #280 | `core::iter::traits::collect::default_extend::unchecked_extender` | `check_iter_unchecked_extender` | yes | 32.61 | 1604.9 |
| 2026-12-23 | #280 | `core::iter::adapters::zip::SpecTrustedRandomAccess::try_get_unchecked` | `check_iter_spec_trusted_random_access` | yes | 34.68 | 1784.0 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C, D) as Extend<(T, U)>>::extend_one_unchecked` | `check_iter_extend_pair_unchecked` | yes | 32.45 | 1604.6 |
| 2026-12-23 | #280 | `core::iter::traits::collect::<(C,) as Extend<(T,)>>::extend_one_unchecked` | `check_iter_extend_one_tuple_unchecked` | yes | 32.29 | 1604.4 |
| 2026-12-23 | #16 | `core::intrinsics::offset` | `check_intrinsic_offset` | yes | 37.26 | 1605.3 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::Handle::perform_next_unchecked` | `check_btree_perform_next_unchecked` | yes | 34.35 | 1599.7 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::Handle::perform_next_back_unchecked` | `check_btree_perform_next_back_unchecked` | yes | 34.02 | 1604.7 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::LazyLeafRange<ValMut>::next_unchecked` | `check_btree_lazy_valmut_next_front_unchecked` | yes | 35.46 | 1603.1 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::LazyLeafRange<ValMut>::next_back_unchecked` | `check_btree_lazy_valmut_next_back_unchecked` | yes | 35.55 | 1602.2 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::LazyLeafRange<Dying>::deallocating_next_unchecked` | `check_btree_lazy_deallocating_next_unchecked` | yes | 39.26 | 1604.1 |
| 2026-12-23 | #77 | `alloc::collections::btree::navigate::LazyLeafRange<Dying>::deallocating_next_back_unchecked` | `check_btree_lazy_deallocating_next_back_unchecked` | yes | 39.56 | 1601.9 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::NodeRef::find_upper_bound_index` | `check_btree_find_upper_bound_index` | yes | 43.62 | 1598.7 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::NodeRef::find_leaf_edges_spanning_range` | `check_btree_find_leaf_edges_spanning_range` | yes | 89.91 | 2562.6 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::NodeRef::find_key_index` | `check_btree_find_key_index` | yes | 39.0 | 1601.2 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::NodeRef::drop_tree` | `check_btree_drop_tree` | yes | 37.6 | 1602.9 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::Handle::deallocating_next` | `check_btree_deallocating_next` | yes | 33.93 | 1601.3 |
| 2026-12-23 | #77 | `alloc::collections::btree::node::Handle::deallocating_next_back` | `check_btree_deallocating_next_back` | yes | 33.92 | 1601.6 |
| 2026-12-23 | #286 | `alloc::collections::VecDeque::copy_slice_reversed::copy_nonoverlapping_reversed` | `check_vec_deque_copy_nonoverlapping_reversed` | yes | 45.02 | 1602.0 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
