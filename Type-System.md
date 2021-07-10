Slink's type system is fundamentally a [Hindley-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) type system with parametric polymorphism similar to other functional languages like Haskell and ML. `Num`, `Mat`, `Bool`, and `Str` are type constants. Lists, tuples, and functions are compound types.

    type : Num | Mat | Bool | Str
         | List<type>
         | (type, type, ...)
         | (type, type, ...) -> type

Lambda functions can be annotated with types for their parameters and return value. Most of the time, correct types can be inferred from usage. However, sometimes type annotations can help the type checker determine how to type the expression. This most commonly happens with the first operand to the `.` or `$` operator. If the first operand to the `.` operator is not known to be a function or a value, the type checker cannot infer a type for the `.` expression.

    >> lam (ls) => ls.push(4);
    Type checking error: untypable expression

       1 | ls => ls.push(4);
         |       ~~~~~~~~~~

    >> lam (ls: List<Num>) => ls.push(4);
    lam (ls) => *: (List<Num>) -> List<Num>

## Type overloading

A unique and experimental feature of Slink is its ability to handle function overloading while retaining the ability to perform Hindley-Milner type inference. Some functions, such as many of Slink's operators, have multiple types called type variants:

    >> op+;
    lam (x, y) => *:
        (Num, Num) -> Num
        (Str, Str) -> Str
        (Mat, Mat) -> Mat
        (Num, Mat) -> Mat
        (Mat, Num) -> Mat
        (List<A>, List<A>) -> List<A>

During type inference, all variants of all functions are considered. Some variants will not be consistant with the usage of the function in the expression. In the expression `op+(5)`, only the variants of `op+` where the second parameter is `Num` will result in a valid type.

    >> op+(5);
    lam (x, y=5) => *:
        (Num) -> Num
        (Mat) -> Mat
