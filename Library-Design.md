> This page is out of date. I, @sritchie, understand a lot more about how the original library was built, and how SICMUtils is organized. I'll be updating this, but please feel free to file an issue or get in touch via one of the chats linked in the sidebar if you need information now.

## pattern.{match, rules}

I haven't dug in here yet, but these two namespaces implement a pattern matcher described in [Adventures in Advanced Symbolic Programming](http://groups.csail.mit.edu/mac/users/gjs/6.945/) by Sussman. This comes into play when describing rules for the simplifier to use.

[core.match](https://github.com/clojure/core.match) works for clj(s) as well, and might be something to compare.

`sicmutils.rules` implements a few of the rulesets that the simplifier uses.

## Value typeclass

Next comes `sicmutils.value`. There _is_ a default implementation, but any type that wants to play well with this library should implement `Value`.

```clojure
(defprotocol Value
  (numerical? [this])
  (nullity? [this])
  (unity? [this])
  (zero-like [this])
  (one-like [this])
  (exact? [this])
  (freeze [this]
    "Freezing an expression means removing wrappers and other metadata from
  subexpressions, so that the result is basically a pure S-expression with the
  same structure as the input. Doing this will rob an expression of useful
  information for further computation; so this is intended to be done just
  before simplification and printing, to simplify those processes.")
  (kind [this]))
```

## Generic Math

Everything builds on an extensible numeric tower of operations defined in `sicmutils.generic`. Generic provides:

- bottom-level methods like `add`, `mul` etc that types should implement.
- slightly-higher-level functions like `+`, `*` that add minor optimizations over top of the generics.

TODO discuss `::number`, `::exact-number`, `::integral` etc.

The library is designed to be extensible to types that implement `Value` and as many generic operations as they can. See [`sicmutils.complex`](https://github.com/littleredcomputer/sicmutils/blob/master/src/sicmutils/complex.cljc) for an example.

Clojurescript numbers don't inherit from a single type like Java's `java.lang.Number`, so we have to be a bit more careful about how to define the numeric tower.

## Compound Types

Discuss:

- Structure
- Matrix
- Polynomial
- Series
- RationalFunction
