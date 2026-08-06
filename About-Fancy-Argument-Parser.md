FancyArgumentParser is an open-source, single-header library for parsing C++
command-line arguments, inspired by Python's `argparse`.

Drop `argparse.h` into your project and you get named and positional arguments
(freely mixed), typed values, flexible arity, value validation, variable
binding and pretty auto-generated help — with no dependencies and no build
steps. It works with **C++11 and later** and is continuously tested on
C++17/20/23 across Linux, macOS and Windows. On C++20 it can also be consumed as
a module (`import argparse;`) and arguments can be declared with keyword-style
designated initializers.

Highlights:
- single header, zero dependencies
- named and positional arguments, freely mixed in any order
- typed values: `int`, `long long`, `double`, `bool`, `string`
- flexible arity, including Python-style `'?'` / `'*'` / `'+'`
- validation: `choices`, numeric ranges, filesystem checks, custom validators
- variable binding straight into your own variables
- optional C++20 module and keyword-style argument specs

This software is distributed under the MIT license — use or modify it in your
projects, commercial or open source, without any royalty.

See the [Tutorial](Tutorial) and [Examples](Examples) to get started, or the
[Class reference](Classes-description) for the full API.

Copyright ©simfeo
