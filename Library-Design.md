> This page is slowly evolving! I, @sritchie, understand a lot more about how the original library was built, and how SICMUtils is organized. I'll be updating this, but please feel free to file an issue or get in touch via one of the chats linked in the sidebar if you need information now.

- [A Map of SICM](#sec-1)
  - [Generics](#sec-1-1)
  - [Numbers](#sec-1-2)
  - [More Interesting Non-Container Types](#sec-1-3)
  - [Not-Quite-Containers, Getting Weirder](#sec-1-4)
  - [Containers](#sec-1-5)
  - [Rapid Fire](#sec-1-6)
  - [SICM and FDG, the books!](#sec-1-7)

# A Map of SICM<a id="sec-1"></a>

## Generics<a id="sec-1-1"></a>

first, there is the extensible "kernel", then all of the physics stuff on top. The more I understand the tidier it gets&#x2026; but here we are!

The whole idea is that you can do everything with a core set of generic operations that you can extend to all sorts of "types", where types is loose here. Just imagine that you can make up any predicate you want and glob types onto it. `::matrix` is a Clojure keyword; I can dispatch on that, and then teach Clojure that existing types, or my new snazzy custom type is a `::matrix`.

`::matrix` with the double-colon actually expands out to a "namespaced keyword" in whatever namespace you write it; `:sicmutils.matrix/matrix` in our system.

the generic operations all live in [generic.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/generic.cljc#L80).

a FEW of them live in [value.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/value.cljc#L32) and are implemented with Clojure's "protocols" vs "multimethods". these are the two available systems for dispatch, and I think Colin hadn't settled on one vs the other. But this is an inconsistency. anyway, [value.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/value.cljc#L32) has the other batch of extensible, core operations.

## Numbers<a id="sec-1-2"></a>

At minimum you expect these operations to all work for numbers. Clojure gives you a "numeric tower" for free, and I link the generic operations with the built-into-Clojure-or-Java-or-Javascript stuff in [numbers.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/numbers.cljc#L47).

(these `.cljc` files work for javascript or java, and this low-level stuff is where most of the special-casing between the platforms occurs)

`numbers.cljc` is mostly uninteresting, because it's so make-what-already-works-in-clojure-work-with-weirdo-new-names it's slightly more interesting if you use Javascript a bunch, since js only has `Number` and `BigInt`; i found a nice third-party implementation of rational numbers and complex numbers and wired those in to interact with `Number` and `BigInt` the way that Clojure does on the JVM, so you get a similar experience on both sides. (rational numbers are key to letting the simplifier do its thing).

-   [complex.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/complex.cljc) hosts the 3rd party complex number bindings for JVM and JS
-   [ratio.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/ratio.cljc) wires in rational numbers to JS

## More Interesting Non-Container Types<a id="sec-1-3"></a>

NOW, numbers are fun&#x2026; but other stuff can implement generics too. Here are the non-container-like extensions. Each of these namespaces defines some new type, maybe some things to do with it, and then installs it into the appropriate methods from generic or value:

[modint.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/modint.cljc) implements modular integers.

[differential.cljc](https://github.com/sicmutils/sicmutils/blob/ca0eac19814c1302332648b885c69c3d794d134b/src/sicmutils/differential.cljc) extends the arithmetic to something a bit more fun&#x2026; a "dual number", which is, like a complex number, a two-real-part thing of the form (a + b\*dx), where "dx" is an "infinitesimal" - meaning, if you square it it goes poof => 0. Magically (we can go into this more) if you implement arithmetic on these things by leaning on this fact: `=f(a + bdx) = f(a) + f'(a)*b*dx=`, then you get "automatic differentiation" for free. derivative(f) = `=(fn [a] (extract-b (f (bundle a (fresh-dx)))))=`. BUT at its root it's just a new thing that can implement the generics!

There's a very similar in-progress type called a `TapeCell` that I'm adding in this PR in `tape.cljc`: <https://github.com/sicmutils/sicmutils/pull/226> we can go into this too, but the idea here is that as you perform some computation, you build up a computation graph as you go by saving a function's output, plus the input graphs and the partial derivatives with respect to each input. Then at the end you can take THAT thing, sort all of the variables you've seen, and then backpropagate the partial derivatives all the way to the beginning. But it works through arbitrary programs! Again, just by augmenting `+`, `-`, `*` and friends&#x2026;

[ series.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/series.cljc) holds `PowerSeries` and `Series`: These are both implementations of the arithmetic operators on lazy sequences, infinite sequences of&#x2026; well, whatever you want! difference is that `PowerSeries` gets interpreted as a single-variable function, and the entries in the sequence are the coefficients of `1, x, x^2` etc, while a `Series` is just&#x2026; any series.

I think there are some abstraction leaks here, probably, but right now if you "apply" a `PowerSeries` as a function, like `(exp-series 10)`, you'll get back a `Series` that you can sum up to whatever order you want. Oh, and it's lazy so if you don't look at it or sum it, nothing happens. This is of course what I wrote up in this ["Power Series, Power Serious"](https://samritchie.io/power-series-power-serious/) post and sent to Doug.

[`numsymb.cljc`](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/numsymb.cljc) contains implementations of all of the operations in `generic` and `value` for SYMBOLS&#x2026; or really "symbolic expressions", since if you want you can tell the system to treat anything you want as a "symbolic literal" by passing it to the `literal-number` function. In particular if you pass a number to `literal-number`, all of these operations like `(+ (literal-number 12) (literal-number 2))` will try to evaluate as they go, but will DEFER evaluation if you'd lose exactness. so `(sin (+ (literal-number 12) 2))` gives you `(sin 14)`, since literal-hood is infectious.

(NOTE: once you have symbolic expressions, you need to simplify them, substitute, evaluate, maybe compile them back to non-symbolic expressions that are functions of the unknowns&#x2026; notes on where that lives coming up!)

`polynomial.cljc` and `rational_function.cljc` are both still quite messy; they're due for my classic rewrite-and-turn-into-an-essay treatment, once I decide I have the time to really digest and understand all of the arithmetic here. But the primary reason these exist now is to make the simplifier work. They are totally great as objects you can do generic arithmetic on in their own right, but the interface /representation isn't good. `polynomial.cljc` lets you factor big expressions so you can do cancellations, or simplify them separately; `rational_function.cljc` lets you do cancellations across the fraction bar. Fun stuff!

## Not-Quite-Containers, Getting Weirder<a id="sec-1-4"></a>

-   [function.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/function.cljc) extends the arithmetic to functions! The idea is that operations on an unapplied function should compose themselves with that function, so (cos sin) is actually `(fn [x] (cos (sin x)))`. Adding two functions `(+ cos sin)` defers the same way, like `(fn [x] (+ (cos x) (sin x)))`&#x2026; BUT there's some allowance for things that are already literal in the language, like `(* 2 cos)` evaluates to `(fn [x] (* 2 (cos x)))`. This lets you write:

```clojure
(fn [q]
  (- (D (compose ((partial 2) Lagrangian) (Gamma q)))
     (compose ((partial 1) Lagrangian) (Gamma q))))
```

a super dense function! `q` is a function from `t -> coordinates`, `(Gamma q)` returns a function, etc etc, maybe TOO dense!

-   [operator.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/operator.cljc) is a wrapper around functions; GJS added this to support "differential operators" like `D`, `Grad, =Div`, `Curl` and friends. The only real difference from functions is that `(* op1 op2)` composes them instead of doing the multiplication trick above, so `(expt D 4)` is a new operator that takes fourth derivatives. If you call `(exp D)` you get back a `Series` (because you apply the `exp` `PowerSeries` to `D`, which RETURNS a `Series` after plugging in `D` for its unknown `x`. Then THAT `Series` can act like a function, since every entry is still an operator, which takes a function and returns a function&#x2026; well, more fun here. But you can see how these ideas / types are starting to meld and play.

## Containers<a id="sec-1-5"></a>

-   A `Structure`, defined in [structure.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/structure.cljc,), is a wrapper around a vector that gives it either up or down variance. These are, respectively, a column and row vector, or a ket and a bra, if you're into Dirac notation. A vector is implicitly an up. The namespace has some good info, but basically the idea here is that it is immensely useful to track this variance info as you go; the derivative of a function that takes an up returns a down, and when you multiply an up by a down they "contract". So multiplying some up increment of a function f's input by the output of `(D f)` at a point will give you an increment of the output in that direction. The original docs for this idea live here: <https://cljdoc.org/d/sicmutils/sicmutils/0.14.0/doc/data-types/structures>
    
    I went ahead and implemented, in a pending PR, all of the generics for Clojure maps and sequences too, so that the derivative-taking machinery would work if you return a dictionary&#x2026; but nothing terribly important to stare at there!
    
    [matrix.cljc](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/matrix.cljc) has a fine-but-not-smoking-fast matrix implementation, and conversions to and from structures. These also implement lots of generics (structure does too of course). A matrix really SHOULD just be a down of ups of the same dimension, and in fact you can convert it to this. But this all confused, as you know from your geometric algebra obsession, so the universe is still split. Matrices act like you think they should, and I do some extra work so make my special matrix type act like an associative Clojure data structure that you can access via `row`, `col`, like `(get-in M [0 1])`, for example, or `(assoc-in M [0 1] "face")` to swap out an element. Matrices can hold symbols, functions, anything you want! Matrices treat numbers, symbols, `Differential` or =TapeCell instances as scalars and pull them in on multiplication. If you take the derivative of a matrix, it'd better have function entries.

## Rapid Fire<a id="sec-1-6"></a>

Care about expression simplification? The simplifier lives in [`sicmutils/simplify.cljc`](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/simplify.cljc); it uses a rules engine, plus a polynomial or rational function based simplifier. The rules live in `sicmutils/simplify/rules.cljc`, and the pattern-matching-and-substitution code lives in `pattern/match.cljc` and `pattern/rule.cljc`. Alexey Radul wrote a more polished version of those ideas at <https://github.com/axch/rules>, so read that instead if you want to understand the implementation&#x2026; I'm porting it over and polishing too, but ethat's not done yet!

How about compiling expressions from symbolic form back to fast code? [`compile.cljc`](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/expression/compile.cljc) holds your answers.

How do you render Clojure as&#x2026; javascript? infix? LaTeX?? Look no further than [`render.cljc`](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/expression/render.cljc).

"I want to take a definite integral". What's that? You want to take a whole COURSE on definite integrals? They live here, in the [Quadrature](https://github.com/sicmutils/sicmutils/tree/master/src/sicmutils/numerical/quadrature) folder, plus [quadrature.cljc](https://github.com/sicmutils/sicmutils/tree/master/src/sicmutils/numerical/quadrature.cljc). All of that code's rendered in [pretty blog form](https://samritchie.io/functional-numerical-methods/) here if you really want to go deep.

`unimin` and `multimin` hold implementations of Brent's method for minimization, golden section search, and the Nelder-Mead Simplex method to find minima of multivariable functions. These folders live in the [quadrature directory](https://github.com/sicmutils/sicmutils/tree/master/src/sicmutils/numerical/quadrature).

The [`interpolate`](https://github.com/sicmutils/sicmutils/tree/master/src/sicmutils/numerical/interpolate) directory has a bunch of code to do polynomial or rational function interpolation, used all over the quadrature code:

[`ode.cljc`](https://github.com/sicmutils/sicmutils/blob/master/src/sicmutils/numerical/ode.cljc) has an interface to either the Apache-Commons Gragg-Bulirsch-Stoer top-notch ODE solver, or Colin Smith's JS implementation used by Clojurescript.

## SICM and FDG, the books!<a id="sec-1-7"></a>

And then, I haven't made this pretty yet, but all of the code for the books FINALLY gets to ride on everything else I've presented here, the "kernel". It all lives in the ["calculus"](https://github.com/sicmutils/sicmutils/tree/master/src/sicmutils/calculus) directory.

# More Notes from Sam's First Pass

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
