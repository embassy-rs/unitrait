# Changelog for unitrait

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- next-header -->
## Unreleased - ReleaseDate

## 2.0.0 - 2026-12-08

Calls go through a dispatch type, and traits can have opaque associated types.

- Breaking: calls go through a dispatch type instead of free functions. Declare it with a `struct NAME;` line between the trait and the `macro` line, and call `NAME::method(...)` instead of `method(...)`. It also implements the trait, and several unitraits in one module may share method names.
- Breaking: trait methods no longer take a visibility. The dispatch type's visibility applies to all of its methods.
- Add opaque associated types: `#[opaque(size = N, align = M)] type Name;` declares a type that callers see as opaque bytes of a fixed maximum size and alignment, named after the dispatch type and the associated type, while the implementation picks the real type. The implementation macro checks at compile time that it fits. Methods take them by value, by reference or pinned, and return them by value, also inside `Option`, `Result`, tuples and arrays.
- Add the `Send`, `Sync`, `Unpin`, `UnwindSafe`, `RefUnwindSafe` and `Copy` bounds on opaque associated types. An opaque type implements only the auto traits declared as its bounds, and the implementation's type must implement them too.
- Add the `Drop` bound on opaque associated types, which drops the value through the symbol named by `#[drop_symbol = "..."]`. Without it, the implementation's type must not need dropping.
- Add the `Clone` bound on opaque associated types, which clones the value through the symbol named by `#[clone_symbol = "..."]`.
- Allow `#[opaque(...)]` inside `#[cfg_attr(...)]`, to pick an opaque type's size and alignment per configuration. The first one whose predicate holds is used.
- Add `#[symbol_prefix = "..."]` on the trait, which derives every symbol name and makes `#[symbol]`, `#[drop_symbol]` and `#[clone_symbol]` optional overrides.
- Fix the implementation macro using an item of the defining module instead of the implementor's type when both have the same name.

## 1.1.0 - 2026-08-26 **YANKED**

Yanked: its opaque associated types were unsound, since they implemented every auto trait
regardless of what the implementation's associated type implemented, which let safe code
send a `!Send` implementation value across threads. Use 2.0.0, which contains everything
this release added.

## 1.0.0 - 2026-08-12

Initial release
