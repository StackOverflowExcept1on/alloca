### What is alloca?

This library allows to allocate `len` bytes on stack and then pass uninitialized memory to Rust code.

### Contents of this directory

- [`alloca.c`](alloca.c) - library source code
- [`x86_64-unknown-linux-gnu/libcalloca.a`](x86_64-unknown-linux-gnu/libcalloca.a) - pre-built static library for `x86_64-unknown-linux-gnu` target

### Compiling vs pre-built library

Compilation should not happen in general case. We use pre-built library to not require C compiler.

However, if for some reason you want to compile C library at build time, use `compile-alloca` feature.
