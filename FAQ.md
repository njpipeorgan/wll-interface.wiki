#### Where is *Mathematica* C/C++ IncludeFiles directory?
Evaluate the following expression in *Mathematica*: 

    SystemOpen[$InstallationDirectory<>"\\SystemFiles\\IncludeFiles\\C"]

---

#### Why is the tensor not changing, when I pass it by reference?
Make sure the tensor in Wolfram Language is a packed array of the correct type. 

When the tensor has a different type than what is stated in `LibraryFunctionLoad`, Wolfram Language will do type conversions before passing the tensor through *LibraryLink*. (sometimes without warning) For example, 

    f = LibraryFunctionLoad[..., ..., {{Real, 1, "Shared"}}, "Void"];
    array = Range[10];
    f[array];
    
In this case, the tensor passed to the *LibraryLink* function is not `array`, but a temporary packed array of real numbers created based on `array`. Whenever this happens, all changes will be applied on the temporary tensor, and `array` will never change. 
