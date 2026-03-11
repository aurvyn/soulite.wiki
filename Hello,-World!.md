So, how do you write a Soulite program anyway? For starters, we can begin with the classic Hello World example.

Create a new source file and call it `hello.sl`. Soulite files always end with the `.sl` extension. If you ever need to use multiple words, the convention is to insert an underscore between them. For example, `hello_world.sl` rather than `helloworld.sl`.

### Learning the Ropes

In the `hello.sl` file, write the following:
```
+std:cout

main | [String]
args:
	cout <| "Hello, world!"
```

Then, run the following commands in the terminal:
```
cargo run -- hello.sl -c hello
./hello
```
> [!NOTE]
> If you're on Windows, do `.\hello` instead of `./hello`.

If `Hello, world!` did print, you've officially written a Soulite program!

### Dissecting a Soulite Program

The syntax may seem a bit strange, so let's go over this code line-by-line:
```
+std:cout
```
The symbol `+` can be used as a prefix to identifiers to indicate that you wanted to import something. For example, `+std` would mean that you want to import Soulite's standard library. However, only writing `+std` would not import `cout`, but rather `std.cout`. Thus, it may be more convenient to be more specific and use `:` to fetch an inner object.

The signature of the `main` function is as follows:
```
main | [String]
```
Like most compiled programming languages, `main` is a special function that always runs first. It has one required parameter with type `[String]`, which means a list of strings. This input value comes from command line arguments. For example, if no arguments were given, the list would be empty.

> [!NOTE]
> The type `[String]` may look similar to `String[n]`, and so you might be tempted to type it that way. Even though they are both valid types, they don't mean the same thing. `[String]` represents a <u>list</u> of strings, which is dynamically allocated. `String[n]` represents an <u>array</u> of `n` strings, which is statically allocated.

The name of the parameter is defined on the following line:
```
args:
```
In cases where pattern matching on parameters would be useful, we could take advantage of many features that this syntax may provide. Since we're not pattern matching here, we just need to declare a name for our parameter. This will be explained in detail later.

> [!WARNING]
> The pattern matching feature on parameters is currently projected to be removed after the pre-alpha stage, in favor of separating the syntax of functions and pattern matching. Until this feature has been overhauled, this page will stay as-is.

Finally, the body of the `main` function:
```
	cout <| "Hello, world!"
```
The keyword `<|` means to insert the value on the right side into the thing on the left side, then performing some extra actions afterward. In this case, `<|` would mean to insert `"Hello, world!"` into `cout` (or "<u>c</u>onsole <u>out</u>put") to print it, where the extra actions would be to insert `"\n"` and flush the stream.