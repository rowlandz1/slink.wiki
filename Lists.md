Lists are one dimensional arrays of other values. Currently, the values in a list can be of different types, but lists are planned to be homogeneous in the future.

    >> mylist = [1, 3, 5, 7, 9, 11];     // list literal
    >> mylist.map(op+(1));               // map
    [2, 4, 6, 8, 10, 12]
    >> mylist.filter(op<(7));            // filter
    [1, 3, 5]
    >> mylist.reduce(1, op*);            // reduce (fold left)
    10395
    >> mylist.len;                       // length
    6
    >> mylist.push(13);                  // append an element
    [1, 3, 5, 7, 9, 11, 13]
    >> zip([0,1,2,3], mylist);           // zip two lists
    [(0, 1), (1, 3), (2, 5), (3, 7)]
    >> list!(2, 4, 6);                   // list from arguments
    [2, 4, 6]
    >> range(4, 9);                      // range of integers
    [4, 5, 6, 7, 8]

Lists can be indexed and sliced similar to indexing and slicing in Python.

    >> mylist[2]                         // indexing (zero-based)
    5
    >> mylist[-1]                        // index from right
    11
    >> mylist[2:5]                       // slicing
    [5, 7, 9]
    >> mylist[2:]                        // split off
    [5, 7, 9, 11]
    >> mylist[:5]                        // truncate
    [1, 3, 5, 7, 9]

When applied to functions, indexing and slicing operations are saved and applied to the output of the function.

    >> f = map(op+(1))[:3];
    >> [10, 11, 13, 16, 20].f;
    [11, 12, 14]