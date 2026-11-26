# The Little Learner

J-Bob and the little learner find proof by equational reasoning, rewritting, 
induction. This is not like a SAT solver which determine satisfiability 
of a finite boolean formula. However this technic is used heavily by provers 
like Rocq and Lean.

At the end of the book, I may go deeper with *Software foundations: Vol 1 
Logical Foundation* and Rocq.

## LISP language notes

The quoted operator ' prevent LISP from evaluating the expression. So, 
`(+ 1 2)` should be evaluated to `3`, but with a quote `'(+ 1 2)` it return 
`(+ 1 2)`.

An if expression has 3 parts : the question, the answer and the else. Example :
`(if sleepy 'coffee '(orange juice))`, if sleepy evaluate to `'t` (true) the 
expression return `coffee`, otherwise it return `(orange juice)`.

The 9 builtins functions are :
- `cons`: add an element to the front of a list
- `car`: return the fist element of a non-empty list
- `cdr`: return the tail of a non-empty list, excluding the first element.
- `atom`: return `'nil` for non-empty list and `'t` for everything else.
- `equal`: return `'t` if arguments have identical values, `'nil` otherwise.
- `natp`: return `'t` if argument is a natural number, `'nil` otherwise.
- `size`: count the number on `cons`s needed to build a value. **It's not the 
number of element in a list.** See the following example :
```
(size 'A)               ; 0
(size '(A))             ; 1
(size '(A B))           ; 2
(size '((A B)))         ; 3
(size '(10 (A 20))      ; 4
(size '((10 (A 20) B))  ; 6
```
- `+`: return the sum of 2 natural number.
- `<`: return `'t` if first argument is less than second, `'nil` otherwise.


User-defined function are written using `defun`, it include the function name, 
a list of name for the function argument, and an expression for the function 
body. Example :
```
(defun list-length (xs)
    (if (atom xs)
        '0
        (+ '1 list-length (cdr xs))))
```

Theorem are defined with `dethm`, the syntax is quite similar to functions.
Example :
```
(dethm natp/list-length (xs)
    (natp list-length (xs)))
```
A theorem is function that is always true.

The book use a proof assistant called J-bob. This assistant can check each step 
when attempting to prove a theorem, but it does not contribute any steps.

A yet-unproved theorem is called a claim, once proved (using J-bob) it's a 
theorem.

## J-Bob

Need to install acl2 : `sudo apt install acl2`.

Then, acl2 can be launched as an interpreter, and j-bob can be imported as :
```
(include-book "j-bob-lang")
(include-book "j-bob")
```

Then, the following functions are of use :

- step : use a theorem  to transform, or a function to induct, to reduce all 
or a part of an expression.
```
(J-Bob/step
  (prelude)
  '(car (cons 'ham 'cheese))
  '(
    (() (car/cons 'ham 'cheese))
  ))

(J-Bob/step
  (prelude)
  '(car (cons (cdr (cons x y)) z))
  '(
    ((1 1) (cdr/cons x y))
    (() (car/cons y z))
  ))
```
- prove : prove a theorem using already proven theorem.
```
(J-Bob/prove
  (prelude)
  '(
    ((dethm my-car-theorem (x y)
       (equal (car (cons x y)) x))
     nil
     ((1) (car/cons x y))
     (() (equal-same x)))
  ))
```
- define : produce a list of proved theorem and functions, used to prove 
further theorem. Theorem in this list must be verified, it's verified 
at runtime. To work with a theorem, use `prov`, to add it in the system 
use `define`.
```
(defun prelude+pair ()
  (J-Bob/define (prelude)
    '(((defun pair (x y)
         (cons x (cons y '())))
       nil))))
```



The positioning work as follow : `()` apply the theorem on the entire 
expression, `(1)`, use the first nexted node, `(1 1)` use the second level 
node, etc.

## Laws

The axiom of cons (initial) :
- The result of a cons is never an atom.
```
(dethm atom/cons (x y)
    (equal (atom (cons x y) 'nil)))
```
- The result of `(car (cons x y))` is always `x`.
```
(dethm car/cons (x y)
    (equal (car (cons x y) x)))
```
- The result of `(cdr (cons x y))` is always `y`.
```
(dethm car/cons (x y)
    (equal (cdr (cons x y) y)))
```
- The result of a cons is never an atom
```
(dethm cons/car+cdr (x)
    (if atom (x) 't (equal (cons (car x) (cdr x)) x)))
```

The axiom of equal :
- Same values are equals.
```
(dethm equal-same (x)
    equal (equal x x) 't)
```
- Order of argument don't matter with equal.
```
(dethm equal-swap (x y)
    equal (equal x y) (equal y x))
```
- Order of argument don't matter with equal.
```
(dethm equal-if (x y)
    if (equal x y) (equal x y) 't)
```

The axiom of if :
- if-true
```
(dethm if-true (x y)
    equal (if 't x y) x)
```
- if-false
```
(dethm if-false (x y)
    equal (if 'nil x y) y)
```
- if-same
```
(dethm if-same (x y)
    equal (if x y y) y)
```
- if-nest-A
```
(dethm if-nest-A (x y z)
    (if x (equal (if x y z) y) 't))
```
- if-nest-B
```
(dethm if-nest-B (x y z)
    (if x 't (equal (if x y z) z)))
```

The axioms of size:
- output of size is a natural number
```
(dethm natp/size (x)
    (equal (natp (size x) 't)))
```
- if x not atom, `size (car x)` is always less than `size x`.
```
(dethm size/car (x)
    (if (atom x) 't (equal (< (size (car x) (size x)) 't))
```
- if x not atom, `size (cdr x)` is always less than `size x`.
```
(dethm size/cdr (x)
    (if (atom x) 't (equal (< (size (cdr x) (size x)) 't))
```

The law of dethm : for any theorem `(dethm name (x1 ... xn) bodyx)`, the 
variables `(x1 .. xn)` can be replaced by expressions `(e1 ... en)`. The result 
`bodye` can be used to rewrite a focus as follow :
- 1. bodye must contains the conclusion `(equal p q)` or `(equal q p)`.
- 2. the conclusion must not be found in the question of any `if` or in the 
argument of any function application.
- 3. if the conclusion can be found in an `if` answer (repectively `else`), 
then the focus must be found in an `if` answer (respectively `else`) with 
the same question.

Example for if:
```
(if (if (equal a 't)
        a
        'nil)
        c
        c)
```
Because of `(equal a 't)`, `a` can be rewrite as `'t`.

The law of defun: for any **total** function (a total function is a function  
that always return a value with any parameters), 
`(dethm name (x1 ... xn) bodyx)` the variables `(x1 .. xn)` can 
be replaced by expressions `(e1 ... en)`. The result `bodye` can be used to 
rewrite a focus as follow.

Non-recursive functions are always total. Recursive function may be total, 
to prove it, we must define a *measure*, that is a natural number that decrease 
at every recursive invocation. For example the function :
```
(defun list? (x)
     (if (atom x) (equal x '()) (list? (cdr x))))
```
Can only be proved by *measuring* `size x`.

Using `if-same`, `if-nest-A` and `if-nest-E` we can do **if lifting**. That's 
a usefull way to simplify equations. Start by duplicate a focus using 
`if-same`, and then use `if-nest-*` to simplify the inner conditions.

Recursions in proof is called *induction*. The natural recursion for a claim 
is called the *inductive premise*, the recusive call that reduce the measuring. 
While proving a recursive function **do not rewrite the inductive premise**.
Build up to induction gradually: prove the theorem with empty list, then with 1 
element, then 2. A pattern should appear, the proof by induction should be 
similar.

To prove a claim C by induction over a list x, prove 
`(if (atom x) C (if C(cdr) C 't))`, where `C(cdr)` is C with x replaced by 
`(cdr x)`.

To prove a claim C by induction over a list x using `car`s and `cons`, prove 
`(if (atom x) C (if C(car) (if C(cdr) C 't) 't))`, where `C(cdr)` is C with 
x replaced by `(cdr x)` and `C(car)` is C with x replaced by `(car x)`. This 
is called **star induction**.

If is *total*, so the question may return anything (not just `'t` and 
`'(nil)`). Chapter 7 show an interesting use of a helper theorem that say 
"function ctx? always return `'t` for all it's truth value". This allow 
substituting using `if-nest`.

To prove a function **total** we must build up a totality claim. Given a 
function `defune name (x1 ... xn) body` and a measure `m`, considere every 
recusive application. The claim is the conjunction for every recursive 
application.

A claim including a recursive function often can't use simple list-induction 
and star induction, instead it have to use a defun induction. That is using 
the function definition to define it's induction transformation. So we know 
how to transform this recursive function while attempting to prove a theorem 
containing it.



