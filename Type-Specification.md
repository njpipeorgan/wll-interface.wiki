## Overview

Currently, *wll-interface* support two categories of types: [scalar types](https://github.com/njpipeorgan/wll-interface/wiki/Type-Specification/#scalar-types) and [tensor types](https://github.com/njpipeorgan/wll-interface/wiki/Type-Specification/#tensor-types). Other types that are supported by *LibraryLink*, *e.g.* sparse arrays, will be added to *wll-interface* later. 

Schematically, a *LibraryLink* function takes a fixed number of arguments (zero or more), and return one result. The types of the arguments and the result have to be specified both in the C++ source code and in Wolfram Language where the function is loaded. In C++ source code, the function should be declared as

    `ReturnType f(ArgumentTypes...);`  

and in Wolfram Language, the types are indicated as the third and fourth argument to `LibraryFunctionLoad`:  

    `LibraryFunctionLoad[(*libpath*), (*name*), {ArgumentTypes...}, ReturnType]`.


Note that the types defined in C++ and Wolfram Language do not have a one-to-one match. For instance, real number in Wolfram Language is of `Real` type, typically double precision floating-point type, which is equivalent to `double` in C++. However, `float`, single precision floating-point type, does not have a Wolfram Language counterpart. *wll-interface* solves this inconsistency by doing automatic type conversions during *LibraryLink* communications. For example, whenever a function is declared to return a `float`, *wll-interface* will first convert it to a `double`, then pass the number through *LibraryLink*. This feature frees the users from worrying about type differences and eliminates potential errors. 

## Scalar types 

| Wolfram Language | *LibraryLink* |  C++ no conversion      |  C++ with conversion       |
|------------------|---------------|-------------------------|----------------------------|
| "Boolean"        | `mbool`       | `bool`                  |                            |
|  Integer         | `mint`        | `int32_t`/`int64_t` \*  |  Other integral types \*\* |
|  Real            | `mreal`       | `double`                | `float`, `long double`     |
|  Complex         | `mcomplex`    | `std::complex<double>`  | `std::complex<T>`          |
|  "Void"          | `void`        | `void`                  |                            |

\* Depends on the target platform.  
\*\* Types that satisfies `std::is_integral_v<T> == true`.

For example, a *LibraryLink* function takes a real number and an integer, multiplies them together, and return the result as a real number. In C++ source code, this function can be declared as

    double multiply(double, int);

and in Wolfram Language, this function is loaded as 

    multiply = LibraryFunctionLoad[(*libpath*), "wll_multiply", {Real, Integer}, Real];

## Tensor types 


