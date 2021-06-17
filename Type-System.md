Slink's type system is fundamentally a [Hindley-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) type system with parametric polymorphism similar to other functional languages like Haskell and ML. `Num`, `Mat`, `Bool`, and `Str` are type constants. Lists, tuples, and functions are compound types.

    type : Num | Mat | Bool | Str
         | List<type>
         | (type, type, ...)
         | (type, type, ...) -> type

Lambda functions can be annotated with types for their parameters and return value. Most of the time, correct types can be inferred from usage. However, sometimes type annotations can help the type checker determine how to type the expression. This most commonly happens with the first operand to the `.` or `$` operator.

    >> lam (ls) => ls.push(4);
    TypeError: cannot determine the type of dot expression
    >> lam (ls: List<Num>) => ls.push(4);
    lam (ls) => *: (List<Num>) -> List<Num>
