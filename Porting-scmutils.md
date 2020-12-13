This page hosts an evolving description of functions and functionality that live in the original [scmutils](https://groups.csail.mit.edu/mac/users/gjs/6946/installation.html) Scheme computer algebra system, and haven't yet been ported to SICMUtils.

A copy of the code from 2015 is hosted in [this Github repository](https://github.com/Tipoca/scmutils/tree/master/src).

> We should probably host a copy here! When we do that, we'll remove this note.

## Kernel

The [`kernel`](https://github.com/Tipoca/scmutils/tree/master/src/kernel) folder contains most of the core data types, mathematical routines and generic interfaces. We have almost everything! This section lists everything left

### Abstract Types

- [ ] `abstract-matrix`
- [ ] `abstract-up`, `abstract-down`

### Partially ported types

There are a few types that we've ported almost completely, but via a breadth-first approach. Everything required to get the SICM textbooks working is here, but there is quite a bit more. The following files need a scan:

- [ ] do an accounting of `matrices.scm` and `structs.scm`, see what's missing
- [ ] `modarith.scm`, check for completeness
- [ ] `operator.scm`, check for completeness
- [ ] `structs.scm`, check for tests we may want to steal

### SI Units

- [ ] The [`units`](https://github.com/Tipoca/scmutils/tree/master/src/units) folder hosts a bunch of physical constants, plus arithmetic on units and the ability to work with numbers and expressions that have units attached.

[#181](https://github.com/littleredcomputer/sicmutils/issues/181) follows our progress on porting this over.


## Numerics

- [ ] Double-double, ie, quadruple-precision arithmetic implemented in `quad-flo.scm`
- [ ] Quaternion implementation! in `kernel/quaternion.scm`

### ODE Integration

Supported methods:
- [ ] Bulirsch-Stoer
- [ ] "quality controlled" runge kutta 4: https://people.cs.clemson.edu/~dhouse/courses/817/papers/adaptive-h-c16-2.pdf
- [ ] quality-controlled Trapezoidal
- [ ] quality-controlled "euler" (qcceuler?)
- [ ] Explicit Gear

#### Known Real?

- [ ] `known-real?` is a predicate in `numbers.scm` - this is a system for registering symbols as "real". The symbolic environment (from `numsymb.scm`) uses this information in the call to `g/conjugate` for symbols and just mirrors the term back out. We could of course do this in the other complex calls.
  - [ ] we could ALSO take this unused idea from `express.scm`:

```scheme
(define (make-real-literal expression)
  (let ((e (make-numerical-literal expression)))
    (add-property! e 'real #t)
    e))
```
and use the metadata field that's now in `Literal`. BUT thinking now, we can actually just attach metadata to symbols themselves and have them respond directly also to `known-real?`.

### numsymb.scm - Literal Numbers and Symbolic Expressions

- [ ] derivative implementation for symbols, investigate
- [ ] TODO improve the sqrt implementation, there are a few cases we don't catch right now, compare to numsymb.scm
- [ ] There are multi-arity versions of most of the functions in here. I don't THINK that you can access these via the generic dispatch system; they must come into play in the polynomial simplifier.
- [ ] Implement / evaluate the versions of functions from `numsymb.scm` that perform constructor simplifications.

(in fact, I think they build this "symbolic environment" that's used to evaluate expressions inside `an:zero?` for abstract number. And these are commented out! So they may not be used at all for now.)

From GJS:

```
;;; Conservative tests...  These tests will return TRUE only if the
;;; default simplifier can prove that the answer is TRUE.  This is a
;;; bad idea to make generic, because it puts a simplification burden
;;; on lots of parts of the system. -- GJS
```

BUT, lots more operations do get logged into this symbolic environment. This is equivalent to registering all of these into `symbolic-operator-table` in `numsymb.cljc`.

- [ ] dynamic toggle for `heuristic-sin-cos-simplify` to prevent this
- [ ] Versions of `+`, `-`, `*`, `/` with constructor simplifications available
- [ ] `heuristic.scm` contains code for "heuristic" rounding of values. You can activate this in numsymb.scm by setting `heuristic-number-canonicalizer`, disabled by default. "Some processes, such as finding the roots of a polynomial, can benefit by heuristic rounding of results (to a nearby rational)"
- [ ] `numerical-expression-canonicalizer` would enable some simplifications - this lives in `general/canonicalizer.scm`.

### Function Descriptor

- [ ] study `litfun.scm` and port the full scope of function descriptor language, including lots of helper functions like `Lagrangian`. There are also many examples here that would make great tests. This can live in `sicmutils.abstract.function.cljc`
- [ ] there is also a "typed function" we don't have that would be interesting to study.

### numeric.scm

- [ ] `:euler`, `:phi`
- [ ] ulp, `same` uses this for comparison, I don't grok it yet. `ulpr` lives there too.

```scheme
(define (ulp x)
 (let ((x (abs (exact->inexact x))))
   (- (* x (+ 1 *machine-epsilon*)) x)))
```

- [ ] more functions like `v/principal-value`:

```scheme
(define (principal-value-minus-pi-to-pi x)
  (if (or (<= x :-pi) (> x :+pi))
      (let ((y (- x (* :+2pi (floor (/ x :+2pi))))))
        (if (< y :+pi)
            y
            (- y :+2pi)))
      x))

(define (principal-value-zero-to-2pi x)
  (if (or (< x 0.0) (>= x :+2pi))
      (- x (* :+2pi (floor (/ x :+2pi))))
      x))

(define ((principal-range period) index)
  (let ((t (- index (* period (floor (/ index period))))))
    (if (< t (/ period 2.))
        t
        (- t period))))
```

- [ ] lots of tests to port for kahan summation in numeric.scm
- [ ] "euclid's algorithm for exact complex numbers":

```
;;; Euclid's algorithm for Exact Complex Numbers
;;;   suggested by William Throwe, to allow simplification
;;;   of rational functions with complex coefficients.

(define (round-complex z)
  (make-rectangular (round (real-part z))
		    (round (imag-part z))))

(define (gcd-complex a b)
  (cond ((zero? a) b)
        ((zero? b) a)
        (else
         (let ((q (round-complex (/ a b))))
           (gcd-complex b (- a (* q b)))))))
```

### better Quadratic roots from hamming without roundoff error

```scheme
;;; From Hamming, gives roots of quadratic without bad roundoff.
;;; a*x^2 + b*x + c = 0

(define (quadratic a b c
                   ;; continuations for each case
                   two-roots
                   #!optional
                   complex-roots
                   double-root
                   linear
                   no-solution)
  (if (zero? a)
      (if (zero? b)
          (if (default-object? no-solution)
              (error "No solution -- QUADRATIC" a b c)
              (no-solution a b c))
          (if (default-object? linear)
              (error "Not QUADRATIC" a b c)
              (linear (/ (- c) b))))
      (let ((d (- (* b b) (* 4 a c))))
        (if (zero? d)
            (let ((root (/ b (* -2 a))))
              (if (default-object? double-root)
                  (two-roots root root)
                  (double-root root)))
            (let ((q (* -1/2 (+ b (* (sgn b) (sqrt d))))))
              (let ((r1 (/ q a)) (r2 (/ c q)))
                (if (or (> d 0)
                        (default-object? complex-roots))
                    (two-roots r1 r2)
                    (complex-roots r1 r2))))))))
```

### cubic solutions from Numerical Recipes

```scheme
;;; From Numerical Recipes... for real coefficients
;;; x^3 + a*x^2 + b*x + c = 0

(define (cubic a b c cont)
  (let ((q (/ (- (square a) (* 3 b)) 9))
        (r (/ (+ (* 2 (cube a)) (* -9 a b) (* 27 c)) 54)))
    (let ((aa
           (* -1
              (sgn r)
              (expt (+ (abs r)
                       (sqrt (- (square r) (cube q))))
                    1/3))))
      (let ((bb (if (zero? aa) 0 (/ q aa))))
        (let ((u (+ aa bb))
              (v (* -1/3 a))
              (w (* (/ (sqrt 3) 2) (- aa bb))))
          (cont (+ u v)
                (+ (* -1/2 u) v (* +i w))
                (+ (* -1/2 u) v (* -i w))))))))
```

### Stirling Numbers from numeric.scm

```scheme
(define (binomial-coefficient n m)
  (assert (and (exact-integer? n) (exact-integer? m) (<= 0 m n)))
  (let ((d (- n m)))
    (let ((t (max m d)) (s (min m d)))
      (define (lp count prod)
        (if (= count t)
            (exact-quotient prod (factorial s))
            (lp (- count 1) (* count prod))))
      (lp n 1))))


(define (stirling-first-kind n k)
  (assert (and (int:<= 1 k) (int:<= k n)))
  (define lp
    (linear-memoize
     (lambda (n k)
       (cond ((int:= n 0)
              (if (int:= k 0) 1 0))
             (else
              (let ((np (int:- n 1)))
                (int:+ (lp np (int:- k 1))
                       (int:* np
                              (lp np k)))))))
     0))
  (lp n k))

#|
(stirling-first-kind 1 1)
;Value: 1

(stirling-first-kind 2 1)
;Value: 1

(stirling-first-kind 2 2)
;Value: 1

(stirling-first-kind 3 1)
;Value: 2

(stirling-first-kind 3 2)
;Value: 3

(stirling-first-kind 5 2)
;Value: 50

(stirling-first-kind 7 3)
;Value: 1624
|#

(define (stirling-second-kind n k)
  (assert (and (int:<= 1 k) (int:<= k n)))
  (define lp
    (linear-memoize
     (lambda (n k)
       (cond ((int:= k 1) 1)
	     ((int:= n k) 1)
	     (else
	      (let ((np (int:- n 1)))
		(int:+ (* k (lp np k))
		       (lp np (int:- k 1)))))))
     0))
  (lp n k))

#|
(stirling-second-kind 5 3)
```
