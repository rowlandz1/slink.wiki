Being a functional language, Slink makes defining and using functions as versatile as possible. Literal function values are introduced with the `lam` keyword, and the `=>` token indicates the begining of the function body. The parameters and return value can be annotated with a type, but type annotation is mostly optional.

    >> lam (x, y) => {x, -y}{y, x};
    lam (x, y) => *: (Num, Num) -> Mat
    >> lam (x, y): Bool => x;
    lam (x, y) => *: (Bool, A) -> Bool
    >> lam (xs: List<Num>) => xs.push(4);
    lam (xs) => *: (List<Num>) -> List<Num>

Type annotations can be generic when a _type variable list_ is given between `<` `>`.

    >> f = lam<A,B>(pair: (A, A), f: (A) -> B) =>
         pair $ lam (x, y) => (f(x), f(y));
    lam (pair, f) => *: ((A, A), (A) -> B) -> (B, B)
    >> f((2, 3), op+(1));
    (3, 4): (Num, Num)

A function with a single parameter and no type annotations can be written using special shorthand syntax:

    >> x => 2*x + 1;
    lam (x) => *:
        (Num) -> Num
        (Mat) -> Mat

Functions can also be defined and called with zero arguments which offers basic support for lazy evaluation.

    >> one = lam () => 10 - 9;
    >> one;
    lam () => *: () -> Num
    >> one();
    1: Num
    >> add = lam (x, y) => lam () => x() + y();
    >> two = add(one, one);
    >> two;
    lam () => *: () -> Num
    >> two();
    2: Num

Two function composition operators `.` and `$` as well as partial application make manipulating functions concise.

## Partial Application

Functions can be partially applied. But unlike other languages, the supplied arguments are applied to the right-most parameters instead of the left-most. This is to motivate the use of partial application as a way to "configure" functions, and generally "configuration parameters" are located further to the right.

    >> affine = lam (x, m, b) => m*x + b;
    >> myline = affine(2, 3);                  // 2x + 3
    >> myline;
    lam (x, m=2, b=3) => *:
        (Num) -> Num
        (Mat) -> Mat
    >> myline(10);
    23: Num
    >> dec = op-(1);
    >> dec(15);
    14: Num

The special argument `_` can be used to indicate which variables should be left unapplied.

    >> oneminus = op-(1, _);
    >> oneminus(0.25);
    0.75 :: Num
    >> f = (lam (x, m, b) => m*x + b)(2, _);   // sets m=2
    >> f(10, 3);
    23 :: Num

Arguments can also be applied using a keyword list. Unlike Python, there is no distinction between keyword parameters and normal parameters. Every parameter can be applied using either its name or its position in the parameter list. However, both methods of referencing parameters cannot be used together in the same argument list. Referring to parameters by name can also be used to "re-apply" parameters in a partially-applied function closure. Currently, this feature is not compatible with the type checker, but support is planned for the future.

    >> affine = lam (x, m, b) => m*x + b;
    >> f = affine(m=2, x=10);
    >> f;
    lam (b, x=10, m=2) -> *: (Num) -> Num
    >> f(m=5);
    lam (b, x=10, m=5) -> *: (Num) -> Num
    >> affine(10, m=2, b=3);                 // WRONG! Cannot mix keyword and positional parameter referencing.
    Error
    
## The `.` Operator

The expression `f.g` denotes the function that first applies the function `f` followed by the function `g`. Note that the order of the operands is the reverse of the corresponding math notation and the dot operator in Haskell.

    >> f = (x => x+1).(x => x*2);
    >> f(10);
    22: Num

If the first operand to the dot operator is a non-function value, it is treated as a function that accepts zero arguments. In other words, the first operand is applied to the second operand (which must be a function). Be careful not to misapply this understanding to function values.

    >> {1 2}{3 4}.inv.transpose;
    {-1.0    0}
    { 2.5  0.5}: Mat
    >> applyTo10 = lam (f) => f(10);
    >> (x => x+1).applyTo10;             // WRONG! not 11
    Type checking error: untypable expression

       1 | (x => x+1).applyTo10;
         |  ~~~~~~~~~~~~~~~~~~~

    >> applyTo10(x => x+1);              // Correct
    11: Num

## The `$` operator

The `.` operator only works when the right-hand function accepts exactly one parameter. The `$` operator allows a tuple of values to be unpacked into the parameters of the right-hand function.

    >> fib = lam (a, b) => (b, a + b);
    >> (1, 1) $ fib $ fib $ fib;
    (3, 5): (Num, Num)

    >> twice = x => (x, x);
    >> double = twice $ op+;
    >> 15.double;
    30: Num

