# Exceptions

By default, all exceptions thrown within *LibraryLink* functions will be caught and handled by *wll-interface*. Typical exceptions in *wll-interface* includes `std::exception` (and its derive classes) in C++ STLs, and six classes implemented by *wll-interface*, corresponding to six types of errors in native *LibraryLink*: 
* `wll::library_type_error`
* `wll::library_rank_error`
* `wll::library_dimension_error`
* `wll::library_numerical_error`
* `wll::library_memory_error`
* `wll::library_function_error`

In the following example, an exception will be thrown with an optional message that describes what has happened, when `x < 0`.

    throw wll::library_numerical_error("sqrt(x) with x < 0");

If this exception is thrown, the result shown in *Mathematica* will be `LibraryFunctionError["LIBRARY_NUMERICAL_ERROR", 4]`, indicating a numerical error being triggered. To retrieve the exception message, we first load `wll_exception_msg` function: 

    exception = LibraryFunctionLoad[(*libpath*), "wll_exception_msg", {}, "UTF8String"];

Then evaluate `exception[]`, and get

    Wolfram Library Exception
    sqrt(x) with x < 0

If you want to disable *wll-interface* exception handling, define `WLL_DISABLE_EXCEPTION_HANDLING` before `#include` statement: 

    #define WLL_DISABLE_EXCEPTION_HANDLING
    #include "wll_interface.h"

In this case, uncaught exceptions will be exposed to the Wolfram Kernel, where they can be analyzed by the debugger. 

# Assertions



# Log


# How to debug

