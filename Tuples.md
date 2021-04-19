Tuples are heterogeneous sequences of values. Conceptually, returning a tuple is a function's way of "returning multiple values" even though a tuple is itself a single value. Because tuples have this special usage, tuples have a special property: whenever a tuple is applied to a function, the contents of the tuple are unpacked into the function's arguments.

    >> f = lam w x y z: [w, x, y, z];
    >> f(1, (2, (3, 4)), 5);            // the contents of any outermost
    [1, 2, (3, 4), 5]                   // tuples are unpacked

This also means that multiple arguments can be applied to a function using the dot operator.

    >> (7, 3).op+;
    10

More examples:

    >> zip([1,2,3], [4,5,6]).map(op*);
    [4, 10, 18]

    >> range(0, 4).zip([1, 11, 111, 1111])
           .filter(lam i x: i%2 == 0)
           .map(snd!);
    [1, 111]