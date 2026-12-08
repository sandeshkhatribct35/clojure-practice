# Clojure Internship Practice

A personal learning repository for understanding Clojure and functional programming, and for preparing for an internship technical assessment. The repository currently uses one Clojure source file for examples and exercises...

## 1. Project Overview

This project is a hands-on record of Clojure practice. The source file contains expressions and small exercises covering arithmetic, functions, conditionals, collections, collection processing, looping, and basic terminal input. It is a learning project, not a finished application.

## 2. Why Clojure?

Clojure is a functional programming language that runs on the Java Virtual Machine (JVM). Its emphasis on immutable data and small composable functions makes it useful for learning how to transform data clearly. Because it runs on the JVM, Clojure programs can also use Java libraries when a project needs them.

## 3. Understanding Clojure

### Functional programming

Functional programming builds programs by composing functions that transform values. Clojure supports this style and provides higher-order functions: functions such as `map`, `filter`, and `reduce` that take other functions as arguments.

```clojure
(map inc [1 2 3])             ; => (2 3 4)
(filter even? [1 2 3 4])      ; => (2 4)
(reduce + [1 2 3 4])          ; => 10
```

### Prefix notation

Clojure places the function or operator before its arguments. The parentheses group a form to evaluate:

```clojure
(+ 2 3)                       ; => 5
(* 4 (+ 2 3))                 ; => 20
```

### Expression evaluation

Clojure evaluates forms (expressions), and each evaluated form produces a value. A source file is not simply processed as unrelated lines: forms can be nested, passed to functions, and combined to describe computations.

### Immutability

Clojure's core data structures are immutable by default. Operations such as `assoc` return an updated map while leaving the original map unchanged:

```clojure
(def account {:fee 3000})
(assoc account :fee 3500)      ; => {:fee 3500}
account                       ; => {:fee 3000}
```

### REPL-driven development

REPL means **Read-Eval-Print Loop**. It reads a form, evaluates it, prints the result, and waits for another form. This gives a developer immediate feedback while exploring code, testing a function, or changing a value. Calva connects VS Code to a Clojure REPL so forms can be evaluated from the editor.

## 4. Clojure vs Other Programming Languages

| Language | Typical strengths and style | How it differs from this project’s Clojure practice |
| --- | --- | --- |
| Python | General-purpose language with a readable, indentation-based syntax and a large ecosystem. | Python uses infix arithmetic such as `2 + 3`; Clojure writes `(+ 2 3)` and commonly uses immutable collection transformations. |
| Java | Statically typed language on the JVM, widely used for enterprise and backend systems. | Clojure also runs on the JVM, but favors concise expressions, dynamic typing, and functional composition over Java’s class-centered style. |
| JavaScript | Commonly used for browser interfaces and also available on servers through runtimes such as Node.js. | JavaScript uses familiar infix operators and mutable objects; Clojure’s forms and immutable collections make data transformations explicit. |

These are broad tendencies, not strict limits: each language supports more than one programming style.

## 5. Technologies and Versions

Versions below were checked on Ubuntu on 2026-11-29:

- **Ubuntu Linux:** 26.04.1 LTS (64-bit), running on a Dell Latitude 5420.
- **OpenJDK:** 21.0.13.1; provides the JVM that runs Clojure.
- **Clojure CLI:** 1.12.7.1681; starts a REPL, runs Clojure forms, and resolves dependencies.
- **`rlwrap`:** 0.47; adds command-line editing support used by `clj`.
- **Visual Studio Code:** 1.148.0.
- **Calva:** 2.0.613; the VS Code extension for Clojure editing and REPL-driven development.
- **Git:** 2.53.0.
- **GitHub CLI:** 2.46.0. The current `gh auth status` check reports invalid saved authentication; authenticate again before relying on authenticated `gh` operations.
- **`deps.edn`:** the Clojure CLI project configuration. This project currently adds `src` to the source paths and declares no application dependencies.

## 6. Learning Journey

The source file is a sequence of small examples and practice exercises. It starts with arithmetic and output, then defines functions and combines them, works with conditionals and collections, and progresses to collection transformations, loops, and terminal input. The separate [daily progress log](DAILY_PROGRESS.md) records the learning history and planned practice.

## 7. Completed Learning Topics

The following topics are represented by working forms or exercises in `src/clojure_practice/core.clj`:

- Arithmetic, evaluation, and output with `println`.
- Function definitions, parameters, function composition, and local bindings with `let`.
- Conditional forms: `if`, `cond`, `when`, `do`, and `case`.
- Vectors, lists, maps, nested maps, and sets; lookup and updates with functions such as `get-in`, `assoc`, `assoc-in`, `update`, and `dissoc`.
- Higher-order collection processing with `map`, `filter`, and `reduce`; iteration with `doseq` and `for`.
- Repetition and accumulation with `loop` and `recur`.
- Basic terminal input with `read-line` and number conversion with `parse-long`.

This list describes what appears in the repository; it does not imply mastery. The input example does not yet validate blank or non-numeric input.

## 8. Installation Requirements and Setup

### Installation requirements

- Ubuntu or another supported Linux distribution.
- OpenJDK 21 or another Java version supported by the project. Clojure must be able to find `java` on `PATH` or through `JAVA_HOME`.
- The Clojure CLI. The official Linux installer also requires Bash, `curl`, and `rlwrap`.
- Git for version control.
- VS Code and Calva for the editor-based REPL workflow; these are optional if using the terminal only.

### Ubuntu setup used for this project

The environment was set up on 2026-11-29. The following commands describe the installation path used for the system packages and official Clojure CLI installer:

```bash
sudo apt update
sudo apt install openjdk-21-jdk rlwrap
curl -fL https://github.com/clojure/brew-install/releases/latest/download/linux-install.sh -o /tmp/clojure-linux-install.sh
chmod +x /tmp/clojure-linux-install.sh
cd /tmp
sudo ./clojure-linux-install.sh
```

The installer was downloaded and inspected before execution. It verifies the Clojure tools archive with a SHA-256 checksum and installs the CLI under `/usr/local`. `JAVA_HOME` is configured in `~/.bashrc` as `/usr/lib/jvm/java-21-openjdk-amd64`; check it in a new terminal with `echo "$JAVA_HOME"`.

Verify the main tools with:

```bash
java -version
echo "$JAVA_HOME"
rlwrap --version
clojure --version
clj --version
git --version
gh --version
code --version
```

Calva is installed from the VS Code Marketplace using extension ID `betterthantomorrow.calva`. Its installed version can be checked in VS Code's Extensions view or with `code --list-extensions --show-versions`.

The existing Clojure project was retained while its workflow moved from Windows to Ubuntu. A terminal REPL was checked by evaluating `(+ 1 2)` and receiving `3`. The project source was executed from its directory with sample input; it completed its name and fee prompts and reported an updated fee of NPR 3500 for an input fee of NPR 3000. The Clojure CLI resolved the Clojure runtime artifacts into the local Maven cache; `deps.edn` itself does not declare application libraries.

The Git remote is configured for [`sandeshkhatribct35/clojure-practice`](https://github.com/sandeshkhatribct35/clojure-practice). A normal collaboration workflow is to create a branch, make a focused change, review the diff, commit it, push the branch, and open a pull request. For example:

```bash
git switch -c docs/update-clojure-guide
git status
git add README.md DAILY_PROGRESS.md
git diff --cached
git commit -m "docs: improve Clojure project guide"
git push -u origin docs/update-clojure-guide
```

GitHub CLI authentication was reported as successfully verified during setup, but the latest read-only `gh auth status` check reports the saved sign-in as invalid. Re-check authentication before using authenticated `gh` operations.

Detailed setup milestones, challenges, and verification notes are in [the November 29 development log](DEVELOPMENT_LOG_2026-11-29.md).

## 9. How to Run the Project

The project has no `-main` function. Its exercises are top-level forms in `core.clj`, including a final example that reads a name and fee from standard input. From a terminal, run:

```bash
cd ~/Projects/clojure-practice
clojure -M -e '(load-file "src/clojure_practice/core.clj")'
```

The program will prompt for a name and monthly tuition fee. `-M` runs code using the current project configuration; `-e` evaluates the supplied Clojure form; `load-file` evaluates the existing source file. This command does not require a `-main` function.

You can also start a terminal REPL in the project directory with `clojure`, then load the file by entering:

```clojure
(load-file "src/clojure_practice/core.clj")
```

The file's `read-line` example waits for input, so the terminal REPL is the simplest way to run the whole file interactively.

## 10. Connecting to the REPL Using Calva

1. Open `~/Projects/clojure-practice` as the VS Code folder.
2. If VS Code asks about workspace trust, trust the folder only if it is the expected project. Calva evaluates code from the workspace.
3. Open the Command Palette with **Ctrl+Shift+P**.
4. Choose **Calva: Start a Project REPL and Connect**.
5. Select **Clojure CLI - clojure-practice** if asked. This connection is already described in the project’s VS Code settings.

Once connected, select a Clojure form and use Calva’s evaluation commands to send it to the REPL and see the result. For the full file, which includes `read-line`, use the terminal instructions above so you can answer its prompts.

## 11. Repository Structure

```text
.
├── .gitignore
├── .vscode/
│   └── settings.json
├── DAILY_PROGRESS.md
├── README.md
├── deps.edn
└── src/
    └── clojure_practice/
        └── core.clj
```

Local Clojure CLI, language-server, and lint caches may appear while using the tools. They are ignored by Git and are not project source files.

## 12. Internship Assessment Objectives

- Explain Clojure forms, prefix notation, immutable values, and basic functional programming.
- Write and compose small functions with clear names and parameters.
- Transform and query collections with standard higher-order functions.
- Read user input and validate it safely.
- Organize code into namespaces and add automated tests.
- Use a REPL to explore and debug code.
- Use Git branches and focused commits to share work through GitHub.
- Communicate progress with clear documentation.

These are learning objectives; completing this list is not claimed by the current source.

## 13. Upcoming Learning Roadmap

The existing progress log identifies these next areas of practice:

1. Validate interactive input and handle blank or non-numeric fees.
2. Write reusable functions with clear names, docstrings, and focused responsibilities.
3. Practice map destructuring, default keyword lookups, and nested updates.
4. Explore sequence operations, threading macros, and lazy sequences.
5. Practice recursion and `loop`/`recur` with small problems.
6. Split code into namespaces and use `require` across files.
7. Write checks with `clojure.test` and run them with the CLI.
8. Handle expected errors with `try`/`catch` and clear messages.
9. Read and write text files using Clojure I/O functions.
10. Build a small command-line program combining input, functions, collections, and validation.
11. Review the project, run its tests, and publish a learning update to GitHub.
