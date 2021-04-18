# Basic Usage

Currently, Slink is implemented as a basic REPL interpreter similar to Python's interactive interpreter.

## Values

A value in Slink can be a `number`, `matrix`, `boolean`, `list`, `tuple` or `function`. Numbers and booleans generally work as expected in other languages

    >> true && false;
    false
    >> 1.1 + 2.2 == 3.3;
    true

Matrices are 2D arrays of `number` values. Addition and subtraction of matrices is performed element-wise, while the `*` operator performs matrix multiplication.

    >> f = {1 2}                          // literal matrix value
           {3 4};
    >> f.inv;                             // call the "inv" function on f
    { -2.0  1.0 }
    {  1.5 -0.5 }

Lists and tuples are both linear collections of other values, for details about the difference between the two, refer their respective sections.

    >> [1, 3, true] + [false, 4];         // lists are denoted with square brackets
    [1, 3, true, false, 4]
    >> (1, 2, 3);                         // tuples are denoted with parentheses
    (1, 2, 3)

Literal function values are denoted with the `lam` keyword, and function application is similar to C or Python.

    >> f = lam x y: 2*x + y;
    >> f;
    lam x y -> *
    >> f(10, 3);
    23

Most of Slink's operators are represented as functions with the special name `op` followed by the operator.

    >> op*(7, 4);
    28

## Operators and Precedence
The set of operators and their precedence is similar to C-style languages.

| Operators | Associativity | Description |
|:---------:|:--------------|:------------|
| `()`      | left          | function application |
| `.`       | left          | function composition |
| `-`       | right         | unary negation |
| `**`      | right         | exponentiation |
| `*` `/` `%`  | left          | multiplicative |
| `+` `-`   | left          | additive |
| `==` `!=` `<=` `>=` `<` `>` | left          | equality/comparison |
| `&&`      | left          | logical AND |
| `\|\|`    | left          | logical OR |
