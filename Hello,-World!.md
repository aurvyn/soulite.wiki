So, how do you write a Soulite program anyway? For starters, we can begin with the classic Hello World example.

Create a new source file and call it `hello.sl`. Soulite files always end with the `.sl` extension. If you ever need to use multiple words, the convention is to insert an underscore between them. For example, `hello_world.sl` rather than `helloworld.sl`.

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