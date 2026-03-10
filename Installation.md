Since Soulite is still in pre-alpha, you will need to compile some tools before running Soulite code. Ensure that Rust is installed and clone this repository. Execute a command like `cargo run -- --help` to see possible commands offered by your Soulite version, or do `cargo run -- -h` for a shorter help message.

Alternatively, you may refer to this page for the same, but formatted, help message:

## Command Line Guide

Usage: `soulite [OPTIONS] <SOULITE_FILE>`

### Arguments
`<SOULITE_FILE>`
 - Path to the Soulite file for compiling
 - *Example:* `soulite main.sl`

### Options
`-t, --transpile <OUTPUT.rs>`
 - Set custom path for the outputted Rust file
 - *Example:* `soulite -t build/main.rs src/main.sl`

`-c, --compile <EXE>`
 - Enable direct compilation and set output file path (requires `rustc`)
 - *Example:* `soulite -c build/main src/main.sl`

`-h, --help`
 - Print help (see a summary with `-h`)

`-V, --version`
 - Print version