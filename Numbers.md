# Numbers

Numeric values in Slink can be one of four subtypes: `int`, `float`, `int-complex`, or `float-complex`. These four sets of numbers are related in the following ways:

* `float` ∪ `int-complex` = `float-complex`
* `float` ∩ `int-complex` = `int`

In general, if the output of an operation is a number, then the subtype of that number will be the most specific type capable of representing the value. So the sum of an `int` an a `float` will be a `float`, and a `int-complex` plus a `float` will be a `float-complex`. The only exception to this rule occurs when the deterministic typing rule would be violated. For any operation, Slink requires the type of the output to be a deterministic function of the types of the inputs. So the absolute value of an `int-complex` will always be a `float` even though |3+4i| is an integer.

The presence of a decimal distinguishes between `int` and `float` values. Imaginary values are written using an `i` suffix. Note that to the parser, a complex value is nothing but a real value added to (or subtracted from) an imaginary value.

    >> 3 + 3;             // integers
    6: Num
    >> 4.2 + 4.8;         // floats
    10.0: Num
    >> (1+1i)*(1+1i);     // int-complex values
    0+2i: Num
    >> 0.5 + 7i + 0.5i;   // float-complex values
    0.5+7.5i: Num
