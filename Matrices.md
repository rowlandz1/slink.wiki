A matrix is a two-dimensional array of `number`-typed values. The elements in a single row are usually separated by whitespace, but a comma can be used for explicit separation:

    >> M = {1 2 1}
           {4 0 3}
           {2 1 0};
    >> {-1 -2 -3};
    { -6 }
    >> {-1, -2  (-3)};
    { -1 -2 -3 }

Addition and subtraction of two matrices is performed element-wise while the `*` operator performs matrix multiplication. Most arithmetic between a matrix and a number distributes the operation across the elements of the matrix. Other common matrix operations include the following:

    >> M.transpose;
    { 1 4 2 }
    { 2 0 1 }
    { 1 3 0 }
    : Mat
    >> M.det;
    13: Num
    >> M.inv;
    { -0.23  0.08  0.46 }
    {  0.46 -0.15  0.08 }
    {  0.31  0.23 -0.62 }
    : Mat

Matrices can be indexed and sliced:

    >> M[1,2];                // [row,col] indexing
    3: Num
    >> M[0,:];                // first row
    { 1 2 1 }
    : Mat
    >> M[0:2,0:2];            // top-left square
    { 1 2 }
    { 4 0 }
    : Mat
    >> M[-1,:];               // last row
    { 2 1 0 }
    : Mat
