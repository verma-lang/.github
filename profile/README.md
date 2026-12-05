<div align="center">

<img src="verma-logo.png" alt="Verma logo" width="150">

# The Verma Programming Language

**A small, typed, TypeScript-flavoured scripting language that is quick to learn and ships as one file.**

[![NPM](https://img.shields.io/npm/v/@nawrasse/verma?color=9EB17C&label=NPM)](https://www.npmjs.com/package/@nawrasse/verma)
[![VS Code Extension](https://img.shields.io/badge/VS%20Code%20Extension-Verma%20Language%20Support-9EB17C)](https://marketplace.visualstudio.com/items?itemName=nawrasse.verma-language)
[![License](https://img.shields.io/badge/License-VPSL%201.1-9EB17C)](https://github.com/verma-lang/.github/blob/main/LICENSE.md)

[Install](#install) | [Quick start](#quick-start) | [Why Verma?](#why-verma) | [The tools](#the-tools) | [Editor support](#editor-support) | [License](#license)

</div>

This is the home of **Verma**: the place for documentation, examples, release notes and bug reports.
Verma files use the `.vrm` extension.

```verma
import { map, sort_by } from "std/arrays"

type Person = { name: string, age: number }

fn oldest(people: Person[]): Person | null {
  let best: Person | null = null
  for p in people {
    if best == null || p.age > best.age {
      best = p
    }
  }
  return best
}

const people: Person[] = [{ name: "Ada", age: 36 }, { name: "Alan", age: 41 }]

const top = oldest(people)
if top != null {
  print(top.name + " is the oldest")
}

print(map(sort_by(people, p => p.age), p => p.name))
```

```
$ verma run tour.vrm

Alan is the oldest

["Ada", "Alan"]
```

## Why Verma?

- **Easy to read, easy to learn.** If you know TypeScript or JavaScript, you already know most of Verma.
  Types are optional: annotate where it helps and the rest is inferred.
- **Mistakes are caught before your program runs.** Types are checked up front, `null` is its own type,
  and errors point at the exact line and column.
- **Concurrency without data races.** Tasks and channels (`spawn`, `chan`, `send`, `recv`, `select`),
  plus `async` / `await`, run cooperatively on a single thread, and Verma detects deadlocks for you.
- **One tool does everything.** Run, type-check, format, test, package, build and debug with a single
  `verma` command. There is nothing else to install and configure.
- **Ship it as one file.** `verma build` bundles your program, its imports and the runtime into a single
  `.js` file or a single native executable.
- **Batteries included.** A standard library for strings, math, arrays, tables, JSON, regular
  expressions, files and the operating system, written in plain Verma.
- **Built-in package manager.** Dependencies come from a local folder or a git repository, and are
  pinned with a content hash in `verma.lock`.
- **Real editor support.** A language server and a debug adapter give you live errors, rename,
  hover, navigation, breakpoints and stepping.
- **Embeddable.** Integrate and execute Verma scripts directly within your JavaScript or TypeScript applications,
  with seamless support for HTML and CSS to build and style interactive websites and applications.

## Install

Verma needs [Node.js](https://nodejs.org) **20 or newer**.

```
npm install -g @nawrasse/verma
```

Check that it worked:

```
verma --version
```

## Quick start

```
echo 'print("Hello, Verma!")' > hello.vrm

verma run hello.vrm
```

Start a project with a package file:

```
verma init
```

Try things out interactively:

```
verma repl
```

## The tools

| Command | What it does |
|---|---|
| `verma run file.vrm [args]` | Type-check, then run. |
| `verma check [path]` | Report type errors without running anything. |
| `verma fmt [path] [--check]` | Format code in the one canonical style. |
| `verma test [path]` | Run `*_test.vrm` files. |
| `verma repl` | An interactive session. |
| `verma build file.vrm [--exe]` | Bundle a program and the runtime into one `.js` file or one native executable. |
| `verma init` / `add` / `remove` / `install` / `list` | The package manager. |
| `verma lsp` / `verma dap` | The language server and debug adapter that editors use. |
| `verma dis file.vrm` | Show the bytecode a program compiles to. |

## A taste of the language

**Errors that help.** A type error points at the line:

```
main.vrm:3:13: error: argument 1: cannot pass number where string is expected

 print(upper(5))
              ^
```

**Tasks and channels.** Spread work across workers and collect the results:

```verma
const jobs: Chan<number> = chan()
const results: Chan<number> = chan(10)

fn worker(id: number) {
  for n in jobs {
    send(results, n * n)
  }
}

for id in range(3) {
  spawn worker(id)
}
for n in range(1, 6) {
  send(jobs, n)
}
close(jobs)

let total = 0
for i in range(5) {
  total += recv(results) || 0
}
print("sum of squares:", total)
```

**Generics.** Library functions keep your types, and you can write your own:

```verma
fn first<T>(xs: T[]): T | null {
  if len(xs) == 0 {
    return null
  }
  return xs[0]
}
```

## Shipping a program

```
verma build app.vrm          # app.js: one file, runs anywhere with Node

verma build app.vrm --exe    # app: one native executable, no Node needed
```

The result contains your program, every module it imports and the runtime, and it behaves exactly like
`verma run`.

## Using Verma from JavaScript

```ts
import { Verma } from "@nawrasse/verma";

const verma = new Verma({ globals: { greet: (name: string) => `hello ${name}` } });
verma.run('print(greet("world"))');
verma.eval("1 + 2");   // 3
```

## Editor support

Install **[Verma Language Support](https://marketplace.visualstudio.com/items?itemName=nawrasse.verma-language)**
(`nawrasse.verma-language`) in Visual Studio Code for syntax highlighting, snippets, live errors,
formatting, rename, navigation and debugging. It uses the `verma` command from the npm package, so
install that first.

## Getting help

- **Found a bug or have an idea?** [Open an issue](../../issues) and include your Verma version
  (`verma --version`), the code that goes wrong and what you expected to happen.
- **Release notes:** see [CHANGELOG.md](https://github.com/verma-lang/.github/blob/main/CHANGELOG.md).
- **Licensing and commercial licenses:** nawrasseandaloussi@gmail.com

## License

Verma is proprietary software under the **Verma Proprietary Software License (VPSL) 1.1**
([LICENSE.md](https://github.com/verma-lang/.github/blob/main/LICENSE.md)). In short:

- **Free** for individuals, students, schools, non-profits and open-source projects. An individual can even
  sell programs built with Verma for free until those programs earn more than **USD 10,000** in any
  12 months.
- **Commercial license: USD 100 per month** for organizations that use Verma for business, and for
  individuals above the revenue threshold.
- **The programs you write are yours**, and the people who run them do not need a license of their own.
- You may not copy, rebrand or resell Verma itself.

This summary is not the agreement. Read [LICENSE.md](https://github.com/verma-lang/.github/blob/main/LICENSE.md) for the binding terms.

Copyright © 2026 Nawrasse Andaloussi Dahman. All rights reserved.
