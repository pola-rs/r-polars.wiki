Conversions (including error handling) between rust and R is the central interface that r-polars provides to rust-polars.
Polars has several hundred methods, so to keep the used conversion patterns tidy and brief prevents the code base from bloating.

### r-polars has the following goals for conversions:
 - conversion syntax in each polars-method should be as brief as possible.
 - conversion behavior should as much as possible be defined one place and not in every method
 - conversion behavior should be modifieable by the r-polars project it self

### r-polars has the following goals specifically for error handling:
 - Error messages must be precise and user friendly. An error a user cannot reasonable understand is effectively a bug in r-polars.
 - r-polars throw errors in its public API, such that any R user can use r-polars without knowing any other type of error handling.
 
 - The error message should provide all needed context.
 - The error handling should not leak memory.
 - The error message should be thrown from where the user made a mistake, not the place where the error internally occurred*.

*footnote: polars syntax uses long method chains. An error thrown from single statement like below
```R
obj$m1()$m2()$m3()
```
it is not obvious if the error occurred in `m1` or `m2` or `m3`. Maybe all three methods uses some underlying fallible R function which also throw errors. This can be very confusing for the user, and take long time to understand why a query is not correct.


## Why does r-polars deviate from vanilla extendr?
(Error handling in vanilla extendr has never stabilized. The community does not agree in one pattern. It is easy to leak memory, if simply throwing an R error from rust)[https://github.com/extendr/extendr/issues/278#issuecomment-922162513]. 

r-polars is currently by far the largest project using extendr and which needs the most elegant error handling. The main extendr devs likely mainly focus one small and simple projects and do not mind too much about error handling and err messages for now. extendr-community only has a few devs and time is precious. Therefore the area has likely been under-prioritized for the r-polars perspective.

(Vanilla extendr leaks memory when using throw_r_error and also when panicking.)[https://github.com/extendr/extendr/issues/549] and the error messages are not very elaborate. Vanilla extendr does not support modifying it's conversions.
 
 