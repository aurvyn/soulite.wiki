So, how do you write a Soulite program anyway? For starters, we can begin with the classic Hello World example.

Create a new source file and call it `hello.sl`. Soulite files always end with the `.sl` extension. If you ever need to use multiple words, the convention is to insert an underscore between them. For example, `hello_world.sl` rather than `helloworld.sl`.

### Learning the Ropes

In the `hello.sl` file, write the following:
```
+std:cout

main args: [String]
	cout <| "Hello, world!"
```
> [!WARNING]
> For indentation, please use tabs instead of spaces! Soulite does not use spaces for indents.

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
main args: [String]
```
Like most compiled programming languages, `main` is a special function that always runs first. It has one required parameter with type `[String]`, which means a list of strings. This input value comes from command line arguments. For example, if no arguments were given, `args` would be an empty list.

> [!NOTE]
> The type `[String]` may look similar to `String[n]`, and so you might be tempted to type it that way. Even though they are both valid types, they don't mean the same thing. `[String]` represents a <u>list</u> of strings, which is dynamically allocated. `String[n]` represents an <u>array</u> of `n` strings, which is statically allocated.

Finally, the body of the `main` function:
```
	cout <| "Hello, world!"
```
The keyword `<|` means to insert the value on the right side into the thing on the left side, then performing some extra actions afterward. In this case, `<|` would mean to insert `"Hello, world!"` into `cout` (or "<u>c</u>onsole <u>out</u>put") to print it, where the extra actions would be to insert `"\n"` and flush the stream.