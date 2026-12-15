# Chapter 1 : Introduction

## 1.1 Overview

### 1.1.1 Quick Start

Readers looking for a quick, hands-on walkthrough rather than technical specifications may jump straight to [Appendix A](/trijezdci/MOCKA/wiki/MOCKA-Manual-A-Example-1), which demonstrates a basic interactive session.

### 1.1.2 Background

MOCKA (Modula-2 COmpiler Karlsruhe) implements Modula-2 according to the third edition of Niklaus Wirth's *Programming in Modula-2* (PIM3) [Wir85], revised following the recommendations in the paper *[On the Maintenance of Classic Modula-2 Compilers](https://arxiv.org)* [Kow18], and extended with modern facilities, including 64-bit platform support.

The toolchain is comprised of a compiler, a binder, and an interactive environment featuring an integrated make utility. Targeting AMD x86-64 hardware, the compiler emits AT&T-syntax assembly that gets assembled into native ELF or Mach-O binaries. The binder then verifies object file consistency, generates module startup routines, and calls the host linker to build the final executable.

Users can invoke these tools individually from the command line (such as in build scripts) or work inside an interactive shell. In shell mode, the built-in make facility resolves module dependencies and handles compilation ordering automatically, eliminating the need for external Makefiles.

## 1.2 Supported Systems

### 1.2.1 64-bit AMD64

The `amd64(PIM)` release (ver2612) supports the following **AMD x86-64** based POSIX operating system families:

* **Linux:** ELF binary format with AT&T syntax assembly
* **BSD (FreeBSD, OpenBSD, NetBSD):** ELF binary format with AT&T syntax assembly
* **macOS:** Mach-O binary format with AT&T syntax assembly

### 1.2.2 32-bit i386

The `x86(PIM)` release (ver2610) supports **Intel x86** based Linux operating systems:
* **32-bit Linux:** ELF binary format with AT&T syntax assembly

It is the last and final 32-bit release and has feature parity with the current 64-bit release for AMD64 (version 2612).

*Other 32-bit platforms supported in the original 1990s GMD distribution are no longer supported.*

## 1.3 Debugger

The compiler provides full STABS debugging support on Linux and basic DWARF support on BSD and macOS.

Full DWARF v4 support on all three platforms is planned but remains a TO DO item.

## 1.4 Libraries and Utilities

Source and compiled modules can be organized into directory-backed libraries on the host file system. Alongside standard libraries covering math, formatted and raw I/O, dynamic allocation, strings, and OS system calls, the release bundles four command-line tools:

* **m2te:** The Modula-2 template engine
* **Formatter:** An source code formatter
* **SyntaxViz:** A generator for rendering syntax diagrams from EBNF
* **Delouser:** A source code translator for updating legacy syntax

## 1.5 Acknowledgements

MOCKA was created between 1988 and 1992 by Friedrich-Wilhelm Schröer, Franz Engelmann, Dirk Schwarz-Hertzner, Helmut Emmelmann, and Jürgen Vollmer at the former GMD research center at the University of Karlsruhe. Following the dissolution of GMD, the open-source i386 release was updated and maintained by Christian Maurer, and since 2018 by Benjamin Kowarsch, who modernized the compiler and ported it to AMD64 (`amd64(PIM)`) as a stepping stone toward the upcoming MOCKA64 toolchain.

---

[« Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 2 : MOCKA Reference Manual »](/trijezdci/MOCKA/wiki/MOCKA-Manual-2-Reference-Manual)
