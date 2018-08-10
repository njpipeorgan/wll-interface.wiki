#### Where is *Mathematica* C/C++ IncludeFiles directory?
Evaluate the following expression in *Mathematica*: 
```Mathematica
SystemOpen[$InstallationDirectory<>"\\SystemFiles\\IncludeFiles\\C"]
```

***

#### How do I debug the *LibraryLink* function code?
*LibraryLink* functions are dynamically linked by the Wolfram Kernel. Evaluate `$ProcessID` in *Mathematica* to get the ID of the running Wolfram Kernel, and attach the debugger to the Wolfram Kernel process. 

***

#### How can I abort the computation of a *LibraryLink* function?
Whether an abort has been called is checked actively by the *LibraryLink* function. Use [`wll::has_abort()`](https://github.com/njpipeorgan/wll-interface/wiki/Function-Reference#bool-has_abort) function to check the abort state if a function is going to run for a long time.

***

#### Why is the tensor not changing, when I pass it by reference?
Make sure the tensor in Wolfram Language is a packed array of the correct type. 

When the tensor has a different type than what is stated in `LibraryFunctionLoad`, Wolfram Language will do type conversions before passing the tensor through *LibraryLink*. (sometimes without warning) For example, 
```Mathematica
f = LibraryFunctionLoad[..., ..., {{Real, 1, "Shared"}}, "Void"];
array = Range[10];
f[array];
```
In this case, the tensor passed to the *LibraryLink* function is not `array`, but a temporary packed array of real numbers created based on `array`. Whenever this happens, all changes will be applied on the temporary tensor, and `array` will never change. 
