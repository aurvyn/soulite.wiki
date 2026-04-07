There are various ways to create variables, either as mutable or immutable:
```
\ constant
TICK_RATE := 1.0

\ immutable variable
initialTime := 60

\ mutable variable
currentTime ;= initialTime

cout <| "Countdown started at {initialTime} seconds"
cout <| "Current time: {currentTime}"
```
Optionally, you may explicitly type your variables if the compiler is having a hard time inferring the correct type:
```
TICK_RATE: R32 = 1.0
initialTime: N32 = 60
currentTime; Z32 = initialTime
```
Here's a table for quick reference:
Syntax|Evaluation Time|Mutable?
-|-|-
`<CONST_NAME> :=`|Compile-Time|No
`<varName> :=`|Run-Time|No
`<varName> ;=`|Run-Time|Yes

> [!TIP]
> Typically, you would want to use immutable variables whenever possible to enable more optimization options for the compiler. This strategy is similar to those used in languages like Rust and Swift.