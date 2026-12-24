# MOCKA Utilities

## Utilities

- [M2TE](#m2te)
- [Formatter](#formatter)
- [SyntaxViz](#syntaxviz)
- [Delouser](#delouser)
- [Lomox](#lomox)

## M2TE

### Synopsis

`m2te` is the Modula-2 Template Engine, a pre-compilation utility that instantiates generic template modules into concrete Modula-2 definition and implementation modules.

It performs three transformations:

1. Expands placeholders of the form `<# Ident #>` using `key = value` definitions read from an argument file.
2. Strips template-level `/* ... */` comments (preserving standard Modula-2 `(* ... *)` comments).
3. Prepends a `(*$GENERATED ... *)` pragma to the top of the generated output file.

### Usage

```sh
m2te <library-filename> <template-name>
```

### File Naming Conventions

Given `<library-filename>` (with extension `.def` or `.mod`) and `<template-name>`:

| Role | Filename Pattern | Example (`m2te IntegerStack.def Stacks`) |
| :--- | :--- | :--- |
| **Argument file** (input) | `<library-filename>.args` | `IntegerStack.def.args` |
| **Template file** (input) | `<template-name>.gen.<ext>` | `Stacks.gen.def` |
| **Generated module** (output) | `<library-filename>` | `IntegerStack.def` |

### Parameter File Format (`.args`)

The `.args` file contains `key = value` pairs matching the `<# Ident #>` placeholders in the template:

```text
ModuleIdent = IntegerStack
TypeIdent = INTEGER
StackSize = 100
```

### Examples

#### Expanding a Definition Module

```sh
m2te IntegerStack.def Stacks
```

* Reads key/value definitions from `IntegerStack.def.args`
* Reads the template source from `Stacks.gen.def`
* Generates `IntegerStack.def`

#### Expanding an Implementation Module

```sh
m2te IntegerStack.mod Stacks
```

* Reads key/value definitions from `IntegerStack.mod.args`
* Reads the template source from `Stacks.gen.mod`
* Generates `IntegerStack.mod`

### Build Script & PIM Make Integration

In PIM Modula-2, template instantiations can be initiate via a `GENLIB` pragma in the importing module's import section so build tools or shell scripts can expand dependencies before invoking `mocka`:

```modula2
(*$GENLIB IntegerStack FROM Stacks FOR
     TypeIdent = INTEGER;
     StackSize = 100
   END; *)

IMPORT IntegerStack;
```

## Formatter

### Synopsis

`Formatter` is a Modula-2 source code formatter that reformats a given Modula-2 source file using a specified indentation width.

It performs the following normalizations:

1. Reformats block indentation to the configured number of spaces.
2. Expands `TAB` characters into spaces.
3. Normalizes `CRLF` line endings to `LF`.
4. Preserves `FF` (form feed) characters while stripping out any other control codes.
5. Saves a backup of the original file with the suffix `.OLD` before writing the formatted output.

### Usage

```sh
Formatter <filename> [indentation]
```

### Arguments

| Argument | Required | Description |
| :--- | :--- | :--- |
| `<filename>` | Yes | Path to the Modula-2 source file (`.def` or `.mod`) to format. |
| `[indentation]` | No | Number of spaces per indentation level (`1` to `8`). Defaults to `2`. |

### Backup Behavior

Before modifying `<filename>`, `Formatter` preserves the original unformatted source as `<filename>.OLD`.

### Examples

#### Format with Default Indentation (2 spaces)

```sh
Formatter MyModule.mod
```

* Preserves the original file as `MyModule.mod.OLD`
* Reformats `MyModule.mod` using 2-space indentation

#### Format with 4-Space Indentation

```sh
Formatter MyModule.def 4
```

* Saves the original file as `MyModule.def.OLD`
* Reformats `MyModule.def` using 4-space indentation


## SyntaxViz

### Synopsis

`SyntaxViz` is a Tcl/Tk application for EBNF grammar visualization (with its diagram renderer based on the SQLite bubble diagram generator).

Given an EBNF grammar file (`.gll`), it:

1. Renders interactive railroad / bubble syntax diagrams onto a Tk canvas.
2. Exports a PostScript (`.ps`) file with the same base name as the input `.gll` file.

### Usage

```sh
SyntaxViz <grammar-file.gll> [production-name]
```

### Arguments

| Argument | Required | Description |
| :--- | :--- | :--- |
| `<grammar-file.gll>` | Yes | Path to the EBNF grammar file (`.gll`) to visualize. |
| `[production-name]` | No | Optional production rule name to render; if omitted, renders all productions in the grammar. |

### Output

* Displays the syntax diagram(s) in a Tk canvas window.
* Writes `<grammar-file>.ps` (PostScript output) alongside or matching the input grammar filename.

### Examples

#### Visualize an Entire Grammar

```sh
SyntaxViz Modula2.gll
```

* Opens the Tk canvas displaying all productions in `Modula2.gll`
* Writes `Modula2.ps`

#### Visualize a Single Production Rule

```sh
SyntaxViz Modula2.gll ProcedureDeclaration
```

* Renders only the `ProcedureDeclaration` production rule


## Delouser

### Synopsis

`Delouser` is a Modula-2 legacy source code converter that automatically migrates deprecated PIM3 constructs ("lice") to clean modern syntax while preserving all existing whitespace, comments, and formatting.

### Automatic Transformations ("Lice" Scrubbed)

| Legacy PIM3 Construct | Modern Replacement |
| :--- | :--- |
| `~`, `&`, `<>` | `NOT`, `AND`, `#` |
| Octal integer literals (`...B`) | Hexadecimal literals (`...H`) |
| Octal character literals (`...C`) | `CHR(...H)` |
| `TRUNC(expr)` | `VAL(CARDINAL, expr)` |
| `FLOAT(expr)` | `VAL(REAL, expr)` |
| Unqualified built-in type casts `Type(expr)` | `SYSTEM.CAST(Type, expr)` *(inserts `IMPORT SYSTEM;` if not already imported)* |

### Diagnostics for Manual Refactoring ("Ticks" Counted)

After applying automatic conversions, `Delouser` scans for and counts remaining legacy constructs that require manual review:

* **Local `MODULE` declarations:** Candidates for extraction into external `PRIVATE TO` modules.
* **Qualified `SYSTEM` type casts:** Calls such as `SYSTEM.WORD(x)`, `SYSTEM.BYTE(x)`, and `SYSTEM.ADDRESS(x)`.

### Usage

```sh
Delouser <filename>
```

### Backup Behavior

Before modifying `<filename>`, `Delouser` preserves the original source file as `<filename>.OLD`.

### Example

```sh
Delouser LegacyModule.mod
```

* Saves the original file as `LegacyModule.mod.OLD`
* Scrubs deprecated PIM3 operators, literals, and casts in `LegacyModule.mod`
* Reports counts of any remaining local `MODULE` declarations or qualified `SYSTEM` casts


## Lomox

### Synopsis

`Lomox` is a command-line utility for extracting local modules from legacy PIM Modula-2 source files into external private API library modules using MOCKA's `PRIVATE TO` syntax.

### Backup Behavior

Before modifying `<filename>`, `Lomox` preserves the original source file as `<filename>.OLD`.

### Example

```sh
Lomox LegacyModule.mod
```

* Saves the original file as `LegacyModule.mod.OLD`
* Creates a private library for any common shared objects
* Creates a private library for every top level local module found
* removes shared objects and local modules from the host module and inserts imports


---

[« Chapter 8 : Template Library](MOCKA-Manual-8-Template-Library) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Appendices »](/trijezdci/MOCKA/wiki/MOCKA-Manual-Appendices)