Slink's type system is fundamentally a [Hindley-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) type system with parametric polymorphism similar to other functional languages like Haskell and ML. `Num`, `Matrix`, `Bool`, and `String` are type constants. List, tuple, and function types can be built from their respective type constructors.

    type : Num | Matrix | Bool | String
         | [type]
         | (type, type, ...)
         | (type, type, ...) -> type

There is no current support for type annotation. The parser and expression evaluator are pretty much completely unaware of the type inference system, but in the future, support for type annotation is planned.
