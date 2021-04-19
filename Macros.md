Since tuples are automatically unpacked into function arguments, passing a tuple _directly_ to a function is inconvenient. The solution is macros! A macro is a special function that accepts an arbitrary number of arguments. Therefore, they cannot be partially applied and new macros cannot be defined in-language. Macros are recognizable because they end in "!".

    >> list!(1, 2, 3, 4);
    [1, 2, 3, 4]
    >> fst!(10, 20, 30);
    10
    >> snd!(10, 20, 30);
    20