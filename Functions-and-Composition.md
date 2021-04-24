# Functions and Composition

Complex computations can be built by composing simpler functions using the dot `.` operator. The expression `f.g` denotes the function that first applies the function `f` followed by the function `g`. Note that the order of the operands is backwards from the corresponding math notation and the dot operator in Haskell.

    >> f = (lam x: x+1).(lam x: x*2);
    >> f(10);
    22

If the first operand to the dot operator is a non-function value, it is treated as a function that accepts zero arguments. In other words, the first operand is applied to the second operand (which must be a function). Be careful not to misapply this understanding to function values.

    >> {1 2}{3 4}.inv.(lam x: x+1);
    { -1.0    0 }
    {  2.5  0.5 }
    >> applyTo10 = lam f: f(10);
    >> (lam x: x+1).applyTo10;           // WRONG! not 11
    lam x -> *
    >> applyTo10(lam x: x+1);            // Correct
    11
    >> (lam x: x+1,).applyTo10;          // Correct: using a tuple
    11

Functions can be partially applied. But unlike other languages, the supplied arguments are applied to the right-most parameters instead of the left-most. This is to motivate the use of partial application as a way to "configure" functions, and generally "configuration parameters" are located further to the right.

    >> affine = lam x m b: m*x + b;
    >> myline = affine(2, 3);            // 2x + 3
    >> myline(10);
    23
    >> dec = op-(1);
    >> dec(10);
    9

Question-mark syntax gives more control over which arguments are applied. the `?` symbols in an argument list indicate which variables should be left unapplied.

    >> oneminus = op(1, ?);
    >> oneminus(0.25);
    0.75
    >> f = (lam x m b: m*x + b)(2, ?);       // partial application is still right-most
    >> f(10, 3);
    23

Arguments can also be applied using a keyword list. Unlike Python, there is no distinction between keyword parameters and normal parameters. Every parameter can be applied using either its name or its position in the parameter list. However, both methods of referencing parameters cannot be used together in the same argument list. Referring to parameters by name can also be used to "re-apply" parameters in a partially-applied function closure.

    >> affine = lam x m b:j m*x + b;
    >> f = affine(m=2, x=10);
    >> f;
    lam b x=10 m=2 -> *
    >> f(m=5);
    lam b x=10 m=5 -> *
    >> affine(10, m=2, b=3);                 // WRONG! Cannot mix keyword and positional parameter referencing.
    Error
    