# Chapter 1 : Introduction

## 1.1 Pre-Preliminary

Readers looking for a quick, hands-on walkthrough rather than technical specifications should jump straight to [Appendix A](/trijezdci/MOCKA/wiki/MOCKA-Manual-A-Example-1), which demonstrates a basic interactive session.

## 1.2 Preliminary

MOCKA (Modula Compiler Karlsruhe) implements Modula-2 according to the third edition of Niklaus Wirth's *Programming in Modula-2* (PIM3) [Wir85], revised following the recommendations in the paper *[On the Maintenance of Classic Modula-2 Compilers](https://arxiv.org)* [Kow18], and extended with modern 64-bit capabilities.

The toolchain comprises a compiler, a binder, and an interactive environment featuring an integrated make utility. Targeting AMD x86-64 hardware, the compiler emits AT&T-syntax assembly that gets assembled into native ELF or Mach-O binaries. The binder then verifies object file consistency, generates module startup routines, and calls the host linker to build the final executable.

Users can invoke these tools individually from the command line (such as in build scripts) or work inside the interactive session mode. In session mode, the built-in make facility resolves module dependencies and handles compilation ordering automatically, eliminating the need for external Makefiles.

## 1.3 Supported Systems

The `amd64(PIM)` release targets **AMD x86-64** processors across three Unix-like operating system families:

* **Linux:** ELF binary format with AT&T syntax assembly
* **BSD (FreeBSD, OpenBSD, NetBSD):** ELF binary format with AT&T syntax assembly
* **macOS:** Mach-O binary format with AT&T syntax assembly

*(Older 32-bit platforms supported in the original 1990s GMD distribution—such as i386, MIPS, SPARC, MC68020, VAX, and Transputer—are retired in this branch.)*

## 1.4 Debugger

MOCKA emits debugging symbols compatible with standard debuggers like `gdb` and `lldb`. *(Full DWARF v4 support remains a work in progress.)*

## 1.5 Libraries and Utilities

Source and compiled modules can be organized into directory-backed libraries on the host file system. Alongside standard libraries covering math, formatted and raw I/O, dynamic allocation, strings, and OS system calls, the release bundles four command-line tools:

* **m2te:** Template engine for Modula-2
* **Formatter:** Automated source code formatter
* **SyntaxViz:** Generator for EBNF syntax diagrams
* **Migration Utility:** Source translator for updating legacy syntax (such as octal literals and `~`, `&`, or `<>` synonyms)

## 1.6 Acknowledgements

MOCKA was created between 1988 and 1992 by Friedrich-Wilhelm Schröer, Franz Engelmann, Dirk Schwarz-Hertzner, Helmut Emmelmann, and Jürgen Vollmer at the former GMD research center at the University of Karlsruhe. Following the dissolution of GMD, the open-source i386 release was updated and maintained by Christian Maurer, and since 2018 by Benjamin Kowarsch, who modernized the compiler and ported it to AMD64 (`amd64(PIM)`) as a stepping stone toward the upcoming MOCKA64 toolchain.

---

[« Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 2 : MOCKA Reference Manual »](/trijezdci/MOCKA/wiki/MOCKA-Manual-2-Reference-Manual)
