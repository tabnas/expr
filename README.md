# @tabnas/expr

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/expr-npm.svg)](https://www.npmjs.com/package/@tabnas/expr)
[![CI](https://github.com/tabnas/expr/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/expr/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/expr-go.svg)](https://pkg.go.dev/github.com/tabnas/expr/go)
[![crates.io](https://tabnas.github.io/status/badges/expr-crate.svg)](https://crates.io/crates/tabnas-expr)
[![tabnas standard](https://tabnas.github.io/status/badges/expr-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

An expression-syntax plugin for the [Tabnas](https://github.com/tabnas/jsonic)
JSON parser, available in TypeScript, Go, and Rust.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

It adds Pratt-parser expressions to Tabnas: infix, prefix, suffix, ternary,
and paren operators with a configurable binding-power (precedence) scale, so
values can include arithmetic, logical, and other expression syntax.
Expressions parse into LISP-style S-expressions (arrays whose first element
is the operator), which a user-supplied evaluator can reduce to values.

This repository contains:

| Path | Description |
|---|---|
| [`ts/`](ts/) | TypeScript / JavaScript implementation (canonical). |
| [`go/`](go/) | Go port. |
| [`rs/`](rs/) | Rust port (crate `tabnas-expr`). See [`rs/README.md`](rs/README.md). |
| [`test/spec/`](test/spec/) | Shared conformance fixtures, exercised by all three runtimes. |

## Tiny example

```js
const { Tabnas } = require('@tabnas/parser')
const { jsonic } = require('@tabnas/jsonic')
const { Expr } = require('@tabnas/expr')

const j = new Tabnas().use(jsonic).use(Expr, {
  evaluate: (rule, ctx, op, terms) => {
    switch (op.src) {
      case '+': return op.prefix ? +terms[0] : terms[0] + terms[1]
      case '*': return terms[0] * terms[1]
      case '(': return terms[0]
      default:  return NaN
    }
  },
})

j.parse('1+2*3')     // => 7
j.parse('(1+2)*3')   // => 9
```

## Documentation

Docs follow the [Diátaxis](https://diataxis.fr) framework.

TypeScript (canonical):

- [Tutorial](ts/doc/tutorial.md). Parse and evaluate your first expression.
- [Guide](ts/doc/guide.md). Recipes: custom operators, function calls,
  ternaries, strict math.
- [Reference](ts/doc/reference.md). Exports, `OpDef` options, types, the
  default operator table.
- [Concepts](ts/doc/concepts.md). Pratt parsing, the binding-power scale,
  design trade-offs.

Go port:

- [Tutorial](go/doc/tutorial.md) ·
  [Guide](go/doc/guide.md) ·
  [Reference](go/doc/reference.md) ·
  [Concepts](go/doc/concepts.md)

Rust port: [`rs/README.md`](rs/README.md) covers use, install, and the
differences from the canonical TypeScript.

## Grammar diagram

The grammar as a railroad/syntax diagram, generated from the live grammar
with [`@tabnas/railroad`](https://github.com/tabnas/railroad):

![expr grammar railroad diagram](ts/doc/grammar.svg)

ASCII version: [`ts/doc/grammar.txt`](ts/doc/grammar.txt).

## License

MIT. Copyright (c) Richard Rodger.
