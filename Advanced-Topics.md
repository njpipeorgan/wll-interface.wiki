On the page, we are going to cover several advanced topics. These topics may involve performance issues, and the caveats of *LibraryLink* and *wll-interface*. 

# Contents

* [Pass tensors by reference](https://github.com/njpipeorgan/wll-interface/wiki/Advanced-Topics/#pass-tensors-by-reference)
* [Avoid extra tensor copies](https://github.com/njpipeorgan/wll-interface/wiki/Advanced-Topics#avoid-extra-tensor-copies)
* ...


# Topics

## Pass tensors by reference

When using *wll-interface*, we can consider Wolfram Language as a C++ caller of our function so that the function signature determines how the arguments are passed to the callee. Commonly, an argument can be passed to the callee in the following ways: 

| Pass by            | Callee gets \*    | Can be changed? | Written as    |
|--------------------|-------------------|-----------------|---------------|
| value              | copy of the value | Yes             | `Type`        |
| constant value     | copy of the value | No              | `const Type`  |
| reference          | argument itself   | Yes             | `Type&`       |
| constant reference | argument itself   | No              | `const Type&` |

\* in a schematic sense

### Wolfram Language → Dynamic library

In the framework of *LibraryLink* communication, tensors that are passed from Wolfram Language follow three memory management possibilities: `Automatic`, `"Constant"`, and `"Shared"`. ([Why is `Manual` ignored?]()) The following table shows how they are matched with C++ type specifications. Even though the argument passing process is more complicate through *LibraryLink*, the *pass-by-what* schematics is followed by *wll-interface*. 

| Dynamic library (C++)     | Wolfram Language   | Owned by         |
|---------------------------|--------------------|------------------|
| `wll::tensor<T,R>`        | `{T,R,Automatic}`  | Wolfram Language |
| `const wll::tensor<T,R>`  | `{T,R,"Constant"}` | Wolfram Language |
| `wll::tensor<T,R>&`       | `{T,R,"Shared"}`   | Both sides       |
| `const wll::tensor<T,R>&` | `{T,R,"Constant"}` | Wolfram Language |

For example, if we are implementing a summation function `sum`, we should choose pass-by-const-reference. Because we are not going to change the content of the input list so that it does not need to be copied. The function signature should look like:

    double sum(const wll::list<double>&);

And the function is loaded as: 

    sum = LibraryFunctionLoad[(*libpath*), "wll_sum", {{Real, 1, "Constant"}}, Real];

**Caveat:** Due to a behavior in the implementation of *LibraryLink* by Wolfram Language, pass a tensor with incorrect type by reference may lead to unexpected result. [Why is the tensor not changing, when I pass it by reference?](https://github.com/njpipeorgan/wll-interface/wiki/FAQ#why-is-the-tensor-not-changing-when-i-pass-it-by-reference)

### Dynamic library → Wolfram Language

*wll-interface* only allows the function to return a tensor by value. The reason why a tensor does not need to be returned by reference can be divided into two cases. First, if the tensor is a local variable, since local variables are destructed by the end of the function, returning references to them causes undefined behavior unless they are never used. Second, if the tensor is initially passed from Wolfram Language as a reference, there is no point to return it because the Kernel already has access to that tensor. For example, an in-place `sort` function may have a signature of `void sort(wll::list<double>&)`. 

## Avoid extra tensor copies

Copying tensors can have various degrees of impact on the performance of *LibraryLink* functions. As an extreme example, function `part` takes a tensor and a index as position then returns the value on that position, where an extra copy of the tensor for each function call is devastating to the performance. 

There are in general two techniques to avoid extra tensor copies, related to resource management in `wll::tensor` class and automatic type conversions.

### Resource management

`wll::tensor` template class is implemented to have four resource management types, specifically, how the memory is managed. 

| `memory_type` | Owned by       | Managed by (APIs)            |
|---------------|----------------|------------------------------|
| `owned`       | wll::tensor    | `malloc`/`free`              |
| `proxy`       | Wolfram Kernel | --/--                        |
| `manual`      | wll::tensor    | `MTensor_new`/`MTensor_free` |
| `shared`      | Both           | --/`MTensor_disown`          |

...

### Type conversions

...

