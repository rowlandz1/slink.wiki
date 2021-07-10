# Basic Usage

Currently, Slink is implemented as a basic REPL interpreter similar to Python's interactive interpreter.

## Values

A value in Slink can be a number, matrix, boolean, string, list, tuple or function. Numbers and booleans generally work as expected in other languages

    >> true && false;
    false: Bool
    >> 1.2 + 4 * 7;
    29.20: Num

Matrices are 2D arrays of number values.

    >> f = {1 2}                          // literal matrix value
           {3 4};
    >> f.inv;                             // call the "inv" function on f
    {-2.00  1.00}
    { 1.50 -0.50}: Mat

A list is a linear collection of a single type of value. A tuple is a linear collection of values of possibly different types.

    >> [1, 2, 3].push(4);                 // list
    [ 1, 2, 3, 4 ]: List<Num>
    >> (1, "Hello");                      // tuple
    (1, "Hello"): (Num, Str)

Literal function values are denoted with the `lam` keyword, and function application is similar to C or Python.

    >> f = lam (x, y) => 2*x + y;
    >> f;
    lam (x, y) => *:
        (Num, Num) -> Num
        (Num, Mat) -> Mat
        (Mat, Mat) -> Mat
        (Mat, Num) -> Mat
    >> f(10, 3);
    23: Num

Most of Slink's operators are also represented as functions with the special name `op` followed by the operator. This is so that operators can be treated as functions.

    >> op*(7, 4);
    28: Num

## Operators and Precedence
The set of operators and their precedence is similar to C-style languages.

| Operators | Associativity | Description |
|:---------:|:--------------|:------------|
| `()` `[]` | left          | function application/indexing |
| `.` `$`   | left          | function composition |
| `-` `!`   | right         | unary operators |
| `**`      | right         | exponentiation |
| `*` `/` `%`  | left          | multiplicative |
| `+` `-`   | left          | additive |
| `==` `!=` `<=` `>=` `<` `>` | left          | equality/comparison |
| `&&`      | left          | logical AND |
| `\|\|`    | left          | logical OR |
