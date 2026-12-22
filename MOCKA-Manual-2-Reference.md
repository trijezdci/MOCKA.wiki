# Chapter 2 : MOCKA Reference Manual

## 2.1 The Compiler

There are three kinds of compilation units in Modula-2:

* **Definition Modules** specify interfaces which may be imported by other modules. Files containing definition modules must end with the suffix `.def`.
* **Implementation Modules** provide the implementation of the corresponding interface. Files containing implementation modules must end with the suffix `.mod`.
* **Program Modules** constitute the main program. A program module file must also end with the suffix `.mod`.

Module name and file name prefix must be identical.

To compile the definition module contained in file `source.def`, invoke the compiler with the shell command (let `$` be the prompt of the operating system):

```sh
$ mocka -s source [ options ]
```

If the definition module is free of errors, a symbol file (`source.sym`) containing the interface description of the module is created.

To compile an implementation module or a program module contained in file `source.mod`, invoke the compiler with the shell command:

```sh
$ mocka -c source [ options ]
```

If the module does not contain any errors, an object file (`source.o`) is created that contains the binary code of the module, along with a reference file (`source.dep`) used for dependency tracking and linking.

Definition modules imported by a compilation unit must have been compiled previously. Their interface description is searched in the current directory, in the directories specified at system invocation, and in the installation-specific system library, in this order.

A definition module must be compiled before the corresponding implementation module. If a definition module is recompiled, the corresponding implementation module and all units importing the module must be recompiled. The system checks the consistency of configurations. In session mode (i.e., using the interactive environment), the system invokes recompilation automatically.

The compiler invocation may be parameterized with two classes of options:
* Compiler option pragmas
* System installation and CLI options

Compiler options and option pragmas are described in Sections 2.4 and 2.5 below.

---

## 2.2 The Binder

The binder performs the Modula-2-specific preparations for the system linker call (such as `ld` on Linux, BSD, and macOS). The binder collects the transitive closure of the imported modules, provides a consistency check on the object files of the modules that together constitute the program, generates an initialization routine that is executed when the program is loaded (to initialize the module bodies), and invokes the system linker with a complete argument list.

To link the object modules of the program module `program`, invoke the system with:

```sh
$ mocka -p program [ options ]
```

If the object files of the program module and of the transitive closure of the modules imported by the program module are found and consistent, an executable program named `program` is generated.

---

## 2.3 Interactive Environment and Make Facility

The MOCKA system components may be used separately in command mode as described above, or integrated in an interactive session mode under the supervision of a built-in programming environment. The interactive environment reduces the number of commands to be typed and provides a make facility to support the development and maintenance of large programs consisting of many compilation units. When MOCKA is used in session mode, the user does not need to manually manage the compilation order.

For a quick walkthrough of session mode, see [Appendix A](/trijezdci/MOCKA/wiki/MOCKA-Manual-A-Example-1). [Appendix B](/trijezdci/MOCKA/wiki/MOCKA-Manual-B-Example-2) describes a multi-module sample session demonstrating the integrated make facility.

To invoke the system in session mode, enter the shell command:

```sh
$ mocka [ options ]
```

In session mode, the user can enter commands to edit or compile compilation units, specify build goals that the system resolves automatically, override options given at system invocation, or execute host shell commands. Build goals—such as generating an executable program for program module `xy`—automatically trigger compilation of all imported definition and implementation modules in the proper dependency order before linking.

The commands available in session mode are:

| Command | Description |
| :--- | :--- |
| `d module` | Edit the definition module `module` stored in `module.def`. If `module` is omitted, the name from the previous `d` or `i` command is used. |
| `i module` | Edit the implementation or program module `module` stored in `module.mod`. If `module` is omitted, the name from the previous `d` or `i` command is used. |
| `s module` | **Goal:** Compile and generate a symbol file (`module.sym`) for definition module `module`, creating symbol files for all transitively imported modules if missing or obsolete. |
| `c module` | **Goal:** Compile and generate an object file (`module.o`) for implementation/program module `module`, plus symbol files for all transitively imported modules if missing or obsolete. |
| `p module` | **Goal:** Compile `module` and all transitively imported modules (if missing or obsolete) and link them into an executable program named `module`. |
| `<empty>` | Resume processing after editing a file, pursuing the goal specified in the previous `s`, `c`, or `p` command. |
| `-option` | Set or toggle a compiler option for the current session (see Section 2.5). |
| `q` | Quit the interactive MOCKA session. |
| `command` | Any other input is passed directly to the underlying Unix shell for execution. |

If an error is detected during compilation in session mode, a listing with interspersed error messages is generated and the configured editor is invoked automatically. Errors may be corrected directly in the listing; upon exiting the editor, the system strips the error messages and writes the updated code back to the source file.

---

## 2.4 System Installation and Command-Line Parameters

The MOCKA system can be configured via default parameters in the wrapper script `mocka` or overridden via command-line options at invocation time.

### Command-Line Flags

| Option | Description |
| :--- | :--- |
| `-version` | Print the compiler's name and version number and exit. |
| `-info` | Display the current options and system installation parameters. |
| `-warn` / `-nowarn` | Enable or disable compiler warning messages. |
| `-elf` / `-noelf` | Enable or disable ELF-conformant AT&T assembly generation (default on Linux and BSD). |
| `-mach` / `-nomach` | Enable or disable Mach-O-conformant AT&T assembly generation (default on macOS). |

The `-elf` and `-mach` options are mutually exclusive.

### Installation and Path Parameters

| Parameter | Description |
| :--- | :--- |
| `-d directory` | Add `directory` to the library search path for imported modules. May be repeated; directories are searched in the order specified after the current working directory. |
| `-D directory` | Specify the output directory where generated files (`.sym`, `.dep`, `.o`, etc.) are placed. Defaults to the current working directory. |
| `-syslib directory` | Specify the installation-specific system library directory, searched after the current directory and any `-d` directories. |
| `-link script` | Specify the executable shell script used to invoke the system linker (`script program objectfile ...`). |
| `-edit script` | Specify the executable shell script used to invoke the editor during `d` or `i` commands (`script sourcefile`). |
| `-asm script` | Specify the executable shell script used to invoke the system assembler. |
| `-list script` | Specify the executable shell script used to generate error listings, invoke the editor, and strip error markers afterward. |

[Appendix D](/trijezdci/MOCKA/wiki/MOCKA-Manual-D-Example-4) shows example implementations of these helper scripts.

---

## 2.5 Compiler Options

Compiler options tell the compiler to control code generation, runtime checks, and output behavior. Options may be specified on the command line at system invocation, interactively during a session, or directly inside a Modula-2 source file.

### Available Options

| Option | Default | Description |
| :--- | :--- | :--- |
| `range` / `norange` | `range` | Enable or disable runtime range checks on assignments and parameter passing. Out-of-bounds values emit a runtime error and abort execution. |
| `index` / `noindex` | `index` | Enable or disable runtime array index bounds checks. Out-of-bounds indices emit a runtime error and abort execution. |
| `Stack_Test` / `noStack_Test` | `noStack_Test` | Control generation of runtime checks for workspace violations in procedure calls (required when using coroutines via `NEWPROCESS` or `TRANSFER`). |
| `S` / `noS` | `noS` | Retain (`S`) or delete (`noS`) the generated AT&T assembly file (`module.s`) after assembling. |
| `static` / `nostatic` | `nostatic` | Link the resulting executable statically (`static`) or dynamically (`nostatic`). |
| `g` / `nog` | `g` | Enable or disable generation of debugging symbol information. |
| `blip` / `noblip` | `blip` | Enable or disable progress counting of processed procedures during semantic analysis. |


### Option Pragma Syntax

* **Command line or session mode:** Prefix the option with a hyphen:
  ```sh
  -norange
  ```
* **Inside Modula-2 source files:** Enclose the option in within an option pragma:
  ```modula2
  <*mocka.option=norange*>
  ```

**Note:** Option pragmas are specific to MOCKA and not portable to other Modula-2 implementations.

---

[« Chapter 1 : Introduction](/trijezdci/MOCKA/wiki/MOCKA-Manual-1-Introduction) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 3 : The Modula-2 Implementation »](/trijezdci/MOCKA/wiki/MOCKA-Manual-3-Implementation)
