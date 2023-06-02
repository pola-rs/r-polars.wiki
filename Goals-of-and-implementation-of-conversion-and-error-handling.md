Conversions (including error handling) between rust and R is the central interface that r-polars provides to rust-polars.
Polars has several hundred methods, so to keep the used conversion patterns tidy and brief prevents the code base from bloating.

### r-polars has the following goals for conversions:
 - conversion should be a good trade-of between simplicity and strictness.
 - default conversions should lean towards simplicity (rlang like use of integerish) with opt-in global options (e.g. bit64 support) allowing stricter conversions. 
 - conversion syntax in each polars-method source code should be as brief as possible.
 - conversion behavior should as much as possible be defined in one place to allow future fast upgrade of every method.
 - Any conversion behavior should be modifiable by the r-polars project it self.

### r-polars has the following goals specifically for error handling:
 - Error messages must be precise and user friendly. An error that user cannot reasonable understand is effectively a bug in r-polars.
 - r-polars throw errors in its public API, such that any R user can use r-polars without knowing any other types of error handling.
 - The error message should provide all needed context.
 - The error handling should not leak memory.
 - The error message should be thrown from where the user made a mistake, not the place where the error internally occurred*.

*footnote: polars syntax uses long method chains. An error thrown from single statement like below
```R
obj1$m1()$m2()$m3(obj2$m4())
```
it is not obvious if the error occurred in `m1` or `m2` or `m3` or `m4`. Maybe all four methods uses some underlying fallible R function which also throw errors. This can be very confusing for the user, and take long time to understand why a query is not correct.


## Why does r-polars deviate from vanilla extendr?
[Error handling in vanilla extendr has never stabilized. The community does not agree in one pattern.](https://github.com/extendr/extendr/issues/278#issuecomment-922162513). 

r-polars is currently the largest project using extendr and therefore needs more advanced error handling. The main extendr devs likely mainly focus on enabling small and simple projects, such that any R dev can start using rust. Therefore extendr devs do not mind too much about error handling and err messages for now. extendr-community only has a few devs and time is precious. Therefore the area has likely been under-prioritized from the r-polars perspective. Without extendr, r-polars would not have been possible, so overall extendr is still great.

[Vanilla extendr leaks memory when using rust throw_r_error() and also when panicking. (issue 549)](https://github.com/extendr/extendr/issues/549) and the conversion error messages are not very elaborate. Vanilla extendr does not support modifying it's internal conversions. r-polars currently uses a macro called `robj_to!` to perform custom conversions, write error messages and forward a rust-like `Result`-enum to R side. On R side we can read the Result-enums, and safely handle or throw the errors without leaking memory. Therefore r-polars is only directly affected by issue 549 as much as `robj_to!` is not adopted everywhere or underlying rust-polars panics.

r-polars [forks extendr here](https://github.com/rpolars/extendr). This fork serves the r-polars repository only. Any deviation from vanilla extendr, should be wrapped up as PR to main extendr which it one day can adopt or not. To day the PRs which r-polars have adopted are:
 - [#473 - Allow extendr to return rust-like Result to R side.](https://github.com/extendr/extendr/pull/473)
 - [#555 - Fix extendr leaking on coversion errors and panics. (not adopted yet, very soon if not adopted in main extendr)](https://github.com/extendr/extendr/pull/555)
 
 
## Conversion error handling examples
 
r-polars uses on R side internally rust-like `Result`. The current encoding of `Result` on R side is `list(ok=?, err=NULL)` for an Ok and `list(ok=NULL, err=?)` for Err, where ? could be any R object. The list encoding turned out to only have a few micro-second overhead which makes it highly performant for the scope of r-polars. [See above PR #473 for benchmark discussion](https://github.com/extendr/extendr/pull/473)


example this rust method takes an offset as i64 and a length as u64. Neither types are available in base R, however R real/double (f64) has integerish (rlang lingo) behavior until 2^53 which is for most purposes just plenty big. r-polars is unlike extendr aware of 2^53 and will throw errors if a user exceed this limit. r-polars also supports bit64 conversion. Therefore the rust method Expr.str_slice takes offset and length input Robj to not use implicit extendr conversion. `robj_to!` macro converts into the desired type or building an error msg that mentions the name of the failed argument. The `?` (questionmark operator) bubbles any conversion Error to R side. PR473 allows extendr to not panic on a Result-Err, but return it encoded to R. The use of term error-encoding covers that on R side any object is an R-object / SEXP. The error state is "encoded" as a list or some other encoding type.

```rust
 pub fn str_slice(&self, offset: Robj, length: Robj) -> Result<Expr, String> {
        let offset = robj_to!(i64, offset)?;
        let length = robj_to!(Option, u64, length)?;

        use pl::*;
        let function = move |s: Series| {
            let ca = s.utf8()?;
            Ok(Some(ca.str_slice(offset, length)?.into_series()))
        };

        Ok(self
            .clone()
            .0
            .map(function, GetOutput::from_type(DataType::Utf8))
            .with_fmt("str.slice")
            .into())
    }
```

on R side the ok-err-Result is decoded using `unwrap()` the name is inspired by rust unwrap. On Err `unwrap()` will raise it to an R-error. On Ok unwrap will access the inner ok-value. Unwrap has a second argument called context, which conveniently adds to the error message. (currently just a string).
 
```R
ExprStr_slice = function(offset, length = NULL) {
  .pr$Expr$str_slice(self, result(offset), result(length)) |>
    unwrap("in str$slice:")
}
```
Notice `offset` and `length` is wrapped in the  `polars:::result()` function. This one is the opposite of `unwrap()` it catches any R error and encodes it as a `Result`. If user passes something that evaluates to an R error to e.g. offset, then `result` will catch the error and forward it to rust side. On rust side `robj_to! + ? ` will immediately return the error back to R side, hereby funneling in arg error to finally reach the polars-method call to unwrap which will add the correct context and throw. This pattern aims to satisfy the stated goal that the correct method should throw the error with the correct context. It is not certain `result()` should always be used as here, maybe not. However when a method takes an argument input which is e.g. Into<Expr>, that is any Robj convertible into an polars Expr, then we can use `wrap_e_result()` on R side which will capture any failed conversion, but blame the correct polars-method where the user made the mistake, and not some general Expr-converter which all methods could be using. Using `unwrap(), result(), and_then(), map(), map_err()` on R side allows to easily pass error multiple times back and forth between R and rust. The R-side definition of something is Into<Expr> is finally if can be converted by public functions pl$col and/or pl$lit into an polars expression. Therefore it makes sense to use these functions to convert and catch any error with `result()`.

A fair question is: Why not just do anything on rust side and keep R code to an absolutely minimum and avoid error handling as much as possible on R side? py-polars do not do that and r-polars implementation should resemble py-polars to not fall into too many rabbit-holes. Extendr error handling has not matured yet. Using `Result` internally on R side is actually quite elegant and expressive. Also often one can try many implementations and pick the best trade-of between R-side and rust-side handling. As a stated goal, r-polars will not use anything but error-throwing in its public API. Thus, no public r-polars method or function could return a `Result`-type.

```