There are various ways to create variables, either as mutable or immutable:
```
\ constant
tick_rate :: 1.0

\ immutable variable
initial_time :- 60

\ mutable variable
current_time := initial_time

cout << "Countdown started at {initial_time} seconds"
cout << "Current time: {current_time}"
```
Optionally, you may explicitly type your variables if the compiler is having a hard time inferring the correct type:
```
tick_rate: R32 : 1.0
initial_time: N32 - 60
current_time: Z32 = initial_time
```
Here's a table for quick reference:
<br>|Evaluation Time|Mutable?
-|-|-
`::`|Compile-Time|No
`:-`|Run-Time|No
`:=`|Run-Time|Yes

> [!TIP]
> Typically, you would want to use immutable variables whenever possible to enable more optimization options for the compiler. This strategy is similar to those used in languages like Rust and Swift.