Lists are one dimensional arrays of other values. Currently, the values in a list can be of different types, but lists are planned to be homogeneous in the future.

    >> mylist = [1, 3, 5, 7, 9, 11];     // list literal
    >> mylist.map(op+(1));               // map
    [ 2, 4, 6, 8, 10, 12 ]: List<Num>
    >> mylist.filter(op<(7));            // filter
    [ 1, 3, 5 ]: List<Num>
    >> mylist.reduce(1, op*);            // reduce (fold left)
    10395: Num
    >> mylist.len;                       // length
    6: Num
    >> mylist.push(13);                  // append an element
    [ 1, 3, 5, 7, 9, 11, 13 ]: List<Num>
    >> zip([0,1,2], mylist);             // zip two lists
    [ (0, 1), (1, 3), (2, 5) ]: List<(Num, Num)>
    >> range(4, 9);                      // range of integers
    [4, 5, 6, 7, 8]: List<Num>

Lists can be indexed and sliced similar to indexing and slicing in Python. List indexing is currently not supported by the type checker.

    >> mylist[2]                         // indexing (zero-based)
    5: Num
    >> mylist[-1]                        // index from right
    11: Num
    >> mylist[2:5]                       // slicing
    [5, 7, 9]: List<Num>
    >> mylist[2:]                        // split off
    [5, 7, 9, 11]: List<Num>
    >> mylist[:5]                        // truncate
    [1, 3, 5, 7, 9]: List<Num>

When applied to functions, indexing and slicing operations are saved and applied to the output of the function.

    >> f = map(op+(1))[:3];
    >> [10, 11, 13, 16, 20].f;
    [11, 12, 14]: List<Num>
