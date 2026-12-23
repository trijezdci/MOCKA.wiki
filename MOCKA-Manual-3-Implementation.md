# Chapter 3 : Implementation

MOCKA `amd64(PIM)` implements the Modula-2 programming language as defined in the third edition of Niklaus Wirth's *Programming in Modula-2* (PIM3) [Wir85], revised according to [Kow18], and extended with fixed-width types and modern systems programming facilities under the **LP64** memory model.

---

## 3.1 Extensions and Dialect Changes

### 3.1.1 Identifiers and Literals
* **Lowline in Identifiers:** The underscore character `_` is treated as a letter and may be used in identifiers.
* **Hexadecimal Literals:** Radix-16 integer literals prefixed with `0x` (e.g., `0xFF`, `0x1000`) are recognised.
* **Removal of Octal Literals:** Legacy `B`- and `C`-suffixed octal literals have been removed from the language.
* **Character Codes:** Character code literals consist of radix-16 numbers prefixed with `0u` (e.g. `0u20AC`)

### 3.1.2 Fixed-Width Whole Number Types

MOCKA provides explicit fixed-width unsigned (`CARDINAL`) and signed (`INTEGER`) types:

* `CARDINAL16` (`0 .. 65535`) and `INTEGER16` (`-32768 .. 32767`)
* `CARDINAL32` (`0 .. 4294967295`) and `INTEGER32` (`-2147483648 .. 2147483647`)
* `CARDINAL64` (`0 .. 18446744073709551615`) and `INTEGER64` (`-9223372036854775808 .. 9223372036854775807`)

Under the **LP64** data model, the traditional Modula-2 whole-number types are defined as aliases to their corresponding fixed-width types:

| Standard Alias | Fixed-Width Type | Width |
| :--- | :--- | :--- |
| `SHORTCARD` | `CARDINAL16` | 16-bit |
| `SHORTINT` | `INTEGER16` | 16-bit |
| `CARDINAL` | `CARDINAL32` | 32-bit |
| `INTEGER` | `INTEGER32` | 32-bit |
| `LONGCARD` | `CARDINAL64` | 64-bit |
| `LONGINT` | `INTEGER64` | 64-bit |

### 3.1.3 Type `BYTE`

The type `BYTE`, exported from module `SYSTEM`, represents an individually addressable 8-bit storage unit (synonymous with `WORD`). No operations other than assignment are defined on `BYTE`. If a formal parameter is of type `BYTE`, the corresponding actual parameter may be of any 1-byte type. If a formal parameter is an open array `ARRAY OF BYTE`, the actual parameter may be of any type.

### 3.1.4 Type `UNICHAR`

The type `UNICHAR` is a 32-bit Unicode character type, representing the full Unicode character set with range `[0u0 .. 0u10FFF]`. Type `CHAR` is upwards compatible with type `UNICHAR` but the reverse requires explicit type conversion, e.g. `unichar :: CHAR`.

### 3.1.5 Operators and Type Conversion

* **Type Conversion Operator:** The `::` operator converts an expression to a specified target type, e.g. `expr :: TargetType`.
* **Type Cast Syntax:** The `TargetType(value)` syntax has been deprecated, its use causes a compile time warning.
* **Operator Synonyms:** The legacy operator synonyms `~`, `&`, and `<>` have been **removed** from the language.

### 3.1.6 Private Modules and Re-Export on Import

* **Local Modules:** Local modules have been deprecated, their use causes a compiler warning.
* **Private Modules (`PRIVATE TO`):** A definition module may restrict visibility to an explicit list of client modules:

```modula-2
DEFINITION MODULE PrivateAPI PRIVATE TO ClientA, ClientB, ClientC;
(* This module can only be imported by ClientA, ClientB, and ClientC *)
```
* **Re-Export on Import (`+`):** Imported modules or identifiers may be re-exported by appending `+` to the module name in an `IMPORT` list:

```modula-2
IMPORT Foo+, Bar+, Baz;
(* Foo and Bar are re-exported; Baz is imported only *)
```

### 3.1.7 Pervasive Procedures

* **TRUNC and FLOAT** are deprecated, their use causes a compiler warning.
* **Unichar Constructor:** Pervasive function `UCHR()` returns the `UNICHAR` value for a given code point.
* **String Length:** Pervasive function `LENGTH` returns the length of `CHAR` and `UNICHAR` character arrays.
* **Extended `VAL(T, x)`:** Safe type transfer function supporting conversions across all built-in scalar types.
* **Truncated Whole-Number Math:** `LOG2(x)`, `POW2(x)`, `LOG10(x)`, and `POW10(x)` for integer/cardinal arguments.

### 3.1.8 Procedures in Module `SYSTEM`

Module `SYSTEM` exports additional low-level intrinsic procedures:
* **Unsafe Type Transfer:** `SYSTEM.CAST(T, x)` reinterprets the bit pattern of `x` as type `T` (requires equal storage sizes).
* **Bitwise Operations:** `SYSTEM.BWAND(x, y)`, `SYSTEM.BWOR(x, y)`, `SYSTEM.BWNOT(x)`.
* **Bitshift Operations:** `SYSTEM.SHL(x, n)` (logical shift left), `SYSTEM.SHR(x, n)` (logical shift right), and `SYSTEM.ASHR(x, n)` (arithmetic shift right).

### 3.1.9 Modern Pragmas

#### 3.1.9.1 Pragma Syntax

Pragma Syntax changed from a `%` prefix to `<*` and `*>` start and end delimiters.

#### 3.1.9.2 Option Pragmas

Compiler options may be set and unset within source files using an implementation specific `option` pragma.

```modula-2
<*mocka.option=index*>
```

#### 3.1.9.3 `<*ENCODING*>` Pragma

When characters with code points larger than `0u7F` (decimal value 127) are present in a source file's comments or quoted literals, the encoding should be specified with an `<*ENCODING=...*>` pragma placed before the module header.

```modula-2
<*ENCODING="UTF8"*> (* specifies Utf8 encoding *)
<*ENCODING="ISO-8859-1"*> (* specifies Latin-1 encoding *)
```

#### 3.1.9.4 `<*FFI*>` Pragma

When a definition module provides a foreign function interface to an assembly or C ABI, the module should be marked with an `<*FFI="C"*>` pragma. This replaces the legacy `FOREIGN` syntax.

```modula-2
DEFINTION MODULE libc <*FFI="C"*>; (* Foreign function interface to libc *>
```

---

## 3.2 Foreign Function Interfacing: Accessing APIs of Other Languages

MOCKA allows procedures implemented in other languages (such as C or assembly) to be called from Modula-2 via **FFI Modules**. An FFI module acts as a definition module without a corresponding Modula-2 implementation module; instead, its object file is produced externally by a C compiler or assembler.

FFI modules place the `<*FFI="C"*>` pragma in the module header.

```modula-2
DEFINTION MODULE libc <*FFI="C"*>; (* Foreign function interface to libc *>
```

An FFI module may declare constants, types, and procedures, but it may not define variables.

On AMD x86-64 (Linux, BSD, and macOS), the compiler adheres to the **System V AMD64 ABI** calling conventions. No implicit data conversion is performed between Modula-2 and C parameters:

| Formal C Parameter Type | Actual Modula-2 Argument |
| :--- | :--- |
| `char` | `CHAR` |
| `int16_t` / `short` | `INTEGER16` (`SHORTINT`) |
| `uint16_t` / `unsigned short` | `CARDINAL16` (`SHORTCARD`) |
| `int32_t` / `int` | `INTEGER32` (`INTEGER`) |
| `uint32_t` / `unsigned int` | `CARDINAL32` (`CARDINAL`) |
| `int64_t` / `long` | `INTEGER64` (`LONGINT`) |
| `uint64_t` / `unsigned long` | `CARDINAL64` (`LONGCARD`) |
| `float` | `REAL` |
| `double` | `LONGREAL` |
| Pointer type (`T *`) | Pointer type or `ADDRESS` |
| `enum` type | Enumeration type |
| `struct` pointer (`struct S *`) | `VAR` parameter of `RECORD` type |
| Array pointer (`T *`) | `VAR` parameter of `ARRAY` type |
| `T *, size_t` / `int` | Open array (`ARRAY OF T`), passed as address and `HIGH(array)` |

The pre-compiled object file (`ModuleName.o`) for an FFI module must be placed in the directory where its symbol file (`ModuleName.sym`) resides before linking. See [Appendix C](/trijezdci/MOCKA/wiki/MOCKA-Manual-C-Example-3) for a complete example.

---

## 3.3 Storage Representations of Modula-2 Objects

MOCKA `amd64(PIM)` uses the **LP64** memory model (`INTEGER` is 32-bit; `LONGINT` and pointers are 64-bit). All types are aligned according to AMD x86-64 ABI requirements:

| Modula-2 Type | Size (Bytes) | Alignment |
| :--- | :--- | :--- |
| `BOOLEAN` | 1 | 1-byte boundary |
| `CHAR` | 1 | 1-byte boundary |
| `BYTE`, `WORD` | 1 | 1-byte boundary |
| Enumeration | 1 or 2 *(1)* | 1-byte or 2-byte boundary |
| `INTEGER16` (`SHORTINT`) | 2 | 2-byte boundary |
| `CARDINAL16` (`SHORTCARD`) | 2 | 2-byte boundary |
| `INTEGER32` (`INTEGER`) | 4 | 4-byte boundary |
| `CARDINAL32` (`CARDINAL`) | 4 | 4-byte boundary |
| `INTEGER64` (`LONGINT`) | 8 | 8-byte boundary |
| `CARDINAL64` (`LONGCARD`) | 8 | 8-byte boundary |
| Subranges | Size of base type | Alignment of base type |
| `REAL` *(2)* | 4 | 4-byte boundary |
| `LONGREAL` *(2)* | 8 | 8-byte boundary |
| `BITSET` | 4 | 4-byte boundary |
| `UNICHAR` | 4 | 4-byte boundary |
| Set types | 4 | 4-byte boundary |
| `ADDRESS` | 8 | 8-byte boundary |
| Pointer types | 8 | 8-byte boundary |
| Opaque types | 8 | 8-byte boundary |
| `PROCEDURE` types | 8 | 8-byte boundary |

1. **Enumeration types:** Enumerations with up to 256 literals occupy 1 byte; enumerations with 257 to 32,767 literals occupy 2 bytes.
2. **Floating-point types:** `REAL` (32-bit single precision) and `LONGREAL` (64-bit double precision) follow the IEEE 754 standard.

---

## 3.4 Type Compatibility Rules

Following PIM3 [Wir85], two types `T1` and `T0` are compatible if `T1 = T0`, if one is a subrange of the other, or if both are subranges of the same base type. A string literal of length 1 is compatible with `CHAR`.

In MOCKA `amd64(PIM)`:
* Alias types (`SHORTINT` / `INTEGER16`, `INTEGER` / `INTEGER32`, `LONGINT` / `INTEGER64`, `SHORTCARD` / `CARDINAL16`, `CARDINAL` / `CARDINAL32`, `LONGCARD` / `CARDINAL64`, and `BYTE` / `WORD`) are strictly identical to their underlying fixed-width types.
* All signed integer types (`INTEGER16`, `INTEGER32`, `INTEGER64`) are expression- and assignment-compatible with one another.
* All unsigned cardinal types (`CARDINAL16`, `CARDINAL32`, `CARDINAL64`) are expression- and assignment-compatible with one another.
* Signed integer and unsigned cardinal types are **assignment-compatible** with one another (subject to runtime range checks when `%range` is active), and `ADDRESS` is compatible with `CARDINAL64` (`LONGCARD`) and pointer types.
* Explicit conversion between distinct types (such as between signed and unsigned types in expressions or between whole numbers and `REAL`/`LONGREAL`) is performed via `VAL(T, x)` or the `::` conversion operator.

---

## 3.5 Operations on Types

The operands of binary operators must be compatible. In arithmetic binary operations involving compatible integer or cardinal types of different widths (e.g., `INTEGER16` and `INTEGER64`), the result takes the type of the wider operand. Constant expressions must fall within the valid range of the other operand's type.

| Type | Available Operations |
| :--- | :--- |
| `BOOLEAN` | `:=`, `AND`, `OR`, `NOT`, `=`, `#` |
| `CHAR` | `:=`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `UNICHAR` | `:=`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `INTEGER16`, `INTEGER32`, `INTEGER64` | `:=`, `+`, `-`, `*`, `DIV`, `MOD`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `CARDINAL16`, `CARDINAL32`, `CARDINAL64` | `:=`, `+`, `-`, `*`, `DIV`, `MOD`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `REAL`, `LONGREAL` | `:=`, `+`, `-`, `*`, `/`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| Enumeration types | `:=`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `BITSET` and Set types | `:=`, `+`, `-`, `*`, `/`, `IN`, `=`, `#`, `<=`, `>=` |
| `ARRAY` types | `:=`, indexing (`a[i]`) |
| `RECORD` types | `:=`, field selection (`r.f`) |
| Pointer types | `:=`, `=`, `#`, dereferencing (`p^`) |
| Opaque types | `:=`, `=`, `#` |
| `PROCEDURE` types | `:=`, `=`, `#`, invocation |
| `ADDRESS` | `:=`, `+`, `-`, `=`, `#`, `<=`, `<`, `>`, `>=` |
| `WORD`, `BYTE` | `:=`, `=`, `#` |

---

## 3.6 Floating-Point Arithmetic

MOCKA `amd64(PIM)` uses standard IEEE 754 single-precision (`REAL`, 32-bit) and double-precision (`LONGREAL`, 64-bit) floating-point arithmetic, generating native x86-64 SSE/SSE2 scalar floating-point instructions.

---

## 3.7 Implementation Restrictions

* **Octal Literals:** Octal literals are not supported.
* **Synonym Symbols**:** Alternative symbols `~`, `&` and `<>` are not supported.
* **Function Return Types:** The result type of a function procedure must be a scalar or pointer type; it cannot be an `ARRAY` or `RECORD` type.
* **Absolute Addressing in Variable Declarations:** Specifying an absolute memory address in a `VAR` declaration (e.g., `VAR x [addr] : T;`) is not supported and produces a compiler error.
* **Module Priorities:** Priority specifications in module headings (e.g., `MODULE M[prio];`) are parsed for compatibility but have no runtime effect.
* **Coroutines (`IOTRANSFER`):** While `NEWPROCESS` and `TRANSFER` are supported (with `-Stack_Test` enabled), hardware interrupt transfer (`IOTRANSFER`) is not implemented.
* **Set Element Range:** Set base types must have ordinal values within the range `0 .. 31`.
* **Type `WORD`:** `WORD` represents a single 8-bit addressable storage unit (byte), not a 64-bit machine word.
* **`ABS` Return Type:** `ABS(x)` returns a value of the exact same type as its argument `x`.
* **`ORD` Argument Domain:** When applied to a signed integer type, the argument to `ORD(x)` must be non-negative.
* **Arithmetic Overflow:** Hardware or runtime arithmetic overflow checks are not generated by the compiler.
* **`WITH` Nesting Depth:** Up to 16 `WITH` statements may be nested simultaneously.
* **`CASE` Label Span:** The difference between the largest and smallest ordinal values of labels in a `CASE` statement must not exceed 2048 (`ORD(max) - ORD(min) <= 2048`). Larger sparse ranges should be split across multiple `CASE` statements or rewritten using `IF-ELSIF`.
* **Type Transfer Size Equality:** `SYSTEM.CAST(T, x)` requires `SIZE(T) = SIZE(x)`.
* **String Constants and `NUL` Termination:** String literals are automatically `0u0`-terminated by the compiler. Because the terminating `0u0` is excluded from the string's logical length, accessing `s[HIGH(s) + 1]` on an open array parameter will trigger an index bounds error when option `index` is active. Use `HIGH(s)` to determine the upper bound of open array string parameters.

---

[« Chapter 2 : MOCKA Reference Manual](/trijezdci/MOCKA/wiki/MOCKA-Manual-2-Reference) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 4 : The System Library »](/trijezdci/MOCKA/wiki/MOCKA-Manual-4-Library)
