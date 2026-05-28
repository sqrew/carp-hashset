# carp-hashset

A robust, generic hash set library for the [Carp language](https://github.com/carp-lang/Carp).

This module provides an idiomatic set abstraction implemented as a high-performance wrapper around Carp's built-in `Map`.

## Features

- **Generic Type Support**: Works with any type that implements `hash` and `=`.
- **Algebraic Operations**: optimized `union`, `intersection`, `difference`, and `symmetric-difference` using `kv-reduce`.
- **Tiered API**: Safe inspection, checked mutation, and functional composition.
- **Zero-Value Integration**: Works with `zero` and `empty?` interfaces.
- **Efficient**: Thin wrapper over the optimized `Map` core, avoiding unnecessary allocations in algebraic operations.

## Design Philosophy

The HashSet module is designed to feel like a first-class collection:

1. **Pragmatic Wrapping**: Uses unit values `()` in the underlying `Map` to minimize memory overhead.
2. **Set Semantics**: Focuses on uniqueness and membership.
3. **High Performance**: Uses `kv-reduce` for set operations to minimize temporary allocations.

## Installation

Add this to your project by loading `hash_set.carp`.

```clojure
(load "path/to/carp-hashset/hash_set.carp")
(use HashSet)
```

## Usage

```clojure
(use HashSet)

(let [s (HashSet.new)]
  (do
    (HashSet.insert! &s &@"apple")
    (HashSet.insert! &s &@"banana")
    (IO.println &(str (HashSet.contains? &s &@"apple"))) ; true
    (HashSet.remove! &s &@"apple")
    (IO.println &(str (HashSet.length &s))))) ; 1
```

## Running Tests

```bash
carp -x test/hash_set_test.carp
```

## License

MIT

---

**Note**: This module currently relies on a bugfix in `Map.put!` to correctly handle length increments during updates. If you encounter incorrect lengths when using duplicate keys, please ensure you are using a version of Carp with the fix applied (see [PR #1557](https://github.com/carp-lang/Carp/pull/1557)).
