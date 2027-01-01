# CHANGELOG

## v0.5.3
- Update dependencies.

## v0.5.2
### New features
- New helper methods `cast_to` and `convert_to` for all types that implement
  `Cast` and `Convert`.
- New function `mix` for all vector types for linear combination.
- `Rgba` has now all the typical vector implementations.
- `Rect` now implements map and its derived functions.

### Documentation
- Helper macros are now hidden in documentation.

## v0.5.1
### Fixes
- Fix `Vec2::pos_of_idx`.

## v0.5.0
### Breaking changes
- `Vec2` no longer supports operators with range.
- Change `PartialOrd` implementation for vectors.
- `Vec2::range` now returns the new range.

### New features
- `Vec2`, `Vec3` and `Vec4` now implement `FromIterator`.
- New type `Mat2`.
- Incorporate the new range.

### Fixes
- Fix `Vec3::normalized`.

## v0.4.1
### New features
- Add methods to `RectExt`: `moved_by`, `set_right`, `set_bottom`, `set_left`,
  `set_top`.
- Implement `Not` for `Vec2`, `Vec3` and `Vec4`.
- Implement `Hash` for `Vec2`, `Vec3`, `Vec4`, `Rect` and `Padding`.
- Make sure that all map traits and const traits are implemented for all
  vectors.
- Add macro `impl_traits!` for simple implementation of some traits.
- Add `into_array` for `Vec2`, `Vec3`, `Vec4` and `Rgba`.

### Fixes
- `Vec3::xz` now returns the proper value.

## v0.4.0
### Breaking changes
- `Vec2::in_range` has been renamed to `Vec2::contains`.
- `Vec2::contains` has been renamed to `Vec2::size_contains`.
- Methods `map`, `contains`, `cast` and `convert` on `Vec2` have been moved to
  trait implementation.
- Methods `map`, `cast` and `convert` on `Vec3` have been moved to trait
  implementation.
- Method `rect_center` on `Vec4` has been moved to trait implementation.
- `Scale` is no longer implemented for every type.

### New features
- Range operations `join`, `valid_range_or_empty`, `intersect`, `intersects`,
  `touches`, `join_gap`, `sub_range`, `sub_range_gap`, `sym_sub_range` for
  `Vec2`.
- New method `Vec2::combine` to combine two vectors.
- New traits `TwoComponent`, `MapExt`, `RangeExt` and `CompArithm` that can add
  methods to types outside this crate. Some are notably implemented to
  `Range<T>`.
- New number traits `Checked`, `Infinity`, `Saturating`.
- New trait `RectExt`.
- New type `Rect`.
- New type `Padding`.
- New type `Rgba`.
- Implement arithmetic on `Vec4`.
- Implement many missing methods on `Vec4`.
- Add checked and saturating arithmetic.

### Changes
- Some functions have been changed to be `const`.

## v0.3.1
### Fixes
- Fix `*=`, `/=` and `%=` for `Vec3`.

## v0.3.0
## New features
- Add `xy` and `yx` for `Vec2`.
- Add new trait `Scale` and method `scale` for `Vec2`.
- Add new traits `LargeType` and `NormalLimits` and range conversion methods to
  `Vec2`.
- Add trait `Two`.
- Add `to_polar` for `Vec2`.
- Add `Vec2::ZERO`.
- Add `cabs` to `Vec2`.
- Add `Vec3`.
- Add basic `Vec4`.

### Changes
- Normalization functions for `Vec2` are now more generic.

### Breaking changes
- `Vec2::from_polar` now takes the arguments in different order.

## v0.2.0
- Add new methods for `Vec2`: `pos_of_idx`, `angle`, `normalized`,
  `norzmalize`, `to`, `from_polar`, `idx_of_pos` and `contains`.
- Add new traits: `ContainingFloat`, `Goniometric`, `Float`, `IntoFloat`,
  `One` and `Zero`.
- Add `Vec2Range`.
- Implement `Cast` for float types.
- Implement `Neg` for `Vec2`.

## v0.1.0
- Add `Vec2`.
