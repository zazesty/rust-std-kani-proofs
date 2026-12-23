# rust-std-kani-proofs

Mechanically verified Kani proof harnesses and negative-control receipts for Rust `std` (`core` / `alloc`), pinned to [`model-checking/verify-rust-std`](https://github.com/model-checking/verify-rust-std) (see [`PIN.toml`](PIN.toml)).

## Scoreboard

<!-- SCOREBOARD:START -->
- **Harnesses proved safe:** 168
- **Unsafe functions covered:** 166
- **Challenges touched:** 14

| Date | Challenge | Crate::Fn | Harness | Unsafe | Kani (s) | Peak RSS (MB) |
|---|---|---|---|---|---|---|
| 2026-12-23 | #282 | `core::slice::iter::Windows::__iterator_get_unchecked` | `check_slice_windows_get_unchecked` | yes | 36.26 | 1778.2 |
| 2026-12-23 | #282 | `core::slice::iter::RChunksMut::__iterator_get_unchecked` | `check_slice_rchunks_mut_get_unchecked` | yes | 37.2 | 1783.6 |
| 2026-12-23 | #282 | `core::slice::iter::RChunks::__iterator_get_unchecked` | `check_slice_rchunks_get_unchecked` | yes | 37.37 | 1779.7 |
| 2026-12-23 | #282 | `core::slice::iter::RChunksExactMut::__iterator_get_unchecked` | `check_slice_rchunks_exact_mut_get_unchecked` | yes | 37.36 | 1781.2 |
| 2026-12-23 | #282 | `core::slice::iter::RChunksExact::__iterator_get_unchecked` | `check_slice_rchunks_exact_get_unchecked` | yes | 38.73 | 1779.8 |
| 2026-12-23 | #282 | `core::slice::iter::IterMut::__iterator_get_unchecked` | `check_slice_iter_mut_get_unchecked` | yes | 36.84 | 1780.8 |
| 2026-12-23 | #282 | `core::slice::iter::Iter::__iterator_get_unchecked` | `check_slice_iter_get_unchecked` | yes | 36.4 | 1781.4 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeToInclusive<usize> as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_to_inclusive_get_unchecked_mut` | yes | 36.28 | 1772.6 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeToInclusive<usize> as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_to_inclusive_get_unchecked` | yes | 35.82 | 1772.7 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeTo<usize> as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_to_get_unchecked_mut` | yes | 37.62 | 1773.9 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeTo<usize> as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_to_get_unchecked` | yes | 37.21 | 1775.3 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeInclusive<usize> as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_inclusive_get_unchecked_mut` | yes | 36.49 | 1775.0 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeInclusive<usize> as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_inclusive_get_unchecked` | yes | 36.63 | 1773.1 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeFull as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_full_get_unchecked_mut` | yes | 35.94 | 1772.7 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeFull as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_full_get_unchecked` | yes | 36.24 | 1771.2 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeFrom<usize> as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_range_from_get_unchecked_mut` | yes | 36.96 | 1774.5 |
| 2026-12-23 | #281 | `core::slice::index::<ops::RangeFrom<usize> as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_range_from_get_unchecked` | yes | 35.78 | 1774.6 |
| 2026-12-23 | #281 | `core::slice::index::<ops::IndexRange as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_index_range_get_unchecked_mut` | yes | 36.58 | 1776.1 |
| 2026-12-23 | #281 | `core::slice::index::<ops::IndexRange as SliceIndex<[T]>>::get_unchecked` | `check_slice_index_index_range_get_unchecked` | yes | 35.96 | 1777.9 |
| 2026-12-23 | #281 | `core::slice::index::<(ops::Bound<usize>, ops::Bound<usize>) as SliceIndex<[T]>>::get_unchecked_mut` | `check_slice_index_bounds_get_unchecked_mut` | yes | 37.48 | 1776.8 |
<!-- SCOREBOARD:END -->

## Verification & Anti-Cheat Contract

Every proof bundle committed under `proofs/` must pass:
1. **Patch integrity:** Only files under `library/` touched; no production code deletions; no banned anti-cheat patterns (`kani::assume(false)`, `assume!(false)`, `#[kani::stub`, `todo!`, `unimplemented!`, `std::process::exit`).
2. **Real Kani pass:** `VERIFICATION:- SUCCESSFUL` under pinned Rust toolchain and Kani commit (`KANI_JOBS=1`).
3. **Negative control:** Injecting `kani::assert(false, "fv-negative-control");` at the end of the harness body must cause Kani verification to fail.

## License & Attribution

Dual-licensed under MIT or Apache-2.0 (`LICENSE.md`), matching upstream Rust (`rust-lang/rust`) and `model-checking/verify-rust-std`.
