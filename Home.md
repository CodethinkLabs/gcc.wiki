GFortran 'extra-legacy' branch

This is a fork of GCC which mainly affects GFortran. It provides basic support for some features which were accepted by vendor-specific Fortran implementations.

* STRUCTURE and RECORD, including the use of '.' as a member access operator
* The ".xor." operator
* More relaxed rules for comparing and assigning types, such as characters to integers and Hollerith constants to characters
* Line continuation for 'include' statements
* The AUTOMATIC statement
* Under-specified array references, so an array declared as A(3,4,5) can be accessed as A(2).
* Repeated declarations of a variable, if the types are compatible.
