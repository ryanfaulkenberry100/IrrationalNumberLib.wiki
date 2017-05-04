## This is a description of the data types and structures used in the library:

* A **rational number** is a Python fraction, as implemented by the Fraction class
* A **real number** is a convergent sequence of rational numbers
* An **eps-function** is a function from rational numbers to natural numbers, where the desired error tolerance for a corresponding real number is taken as input, and the nth element of said real number is output, where any element e > n of the real number is within the input error tolerance
* A **Bishop number** (see https://en.wikipedia.org/wiki/Errett_Bishop) is a 2-tuple (x, e), where x is a real number and e is an eps-function

Currently, Bishop numbers (specifically, their members) are user-defined, though there exists a helper function bish(r) that takes a rational number as input and returns a corresponding Bishop number.