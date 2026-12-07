# Extended Markdown Table CLI

[Extended Markdown Table Specs](https://github.com/liberdade-organizacao/extended-markdown-table)

## Usage

`mdt` reads Markdown tables from an input source and writes the processed output to an output source. It supports the extended Markdown table syntax described in the reference specification.

Run the application with one of the following commands:

```
mdt -h
```

Pass the following options:

```
-i <FILE>  Input file (default: stdin)
-o <FILE>  Output file (default: stdout)
-h         Show this help message
```

Read tables from a file and write the result to another file:

```
mdt -i input.md -o output.md
```

Read tables from standard input and write the result to standard output:

```
cat input.md | mdt
```

## Build

Build the application for local usage:

```
make
```

This command runs `cargo build` and copies the binary to `mdt.exe` in the project root. Run the binary from that folder.

## Develop

Run the test suite for local development:

```
make test
```

This command runs `cargo test`.
