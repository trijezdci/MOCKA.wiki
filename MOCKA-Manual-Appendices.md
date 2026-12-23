## Appendix A : First Steps with the MOCKA System

To ease the first steps with the MOCKA system, we present here a demo session that involves editing, compiling, binding, and executing of a program module that has no imports (besides an import of module `InOut` which is located in the system library).

First, to invoke the MOCKA system in session mode, type (let `$` be the prompt of the operating system):

```sh
$ mocka
```

The MOCKA system responds with the version number and then enters the session mode. Now you can enter one of the commands that are available for session mode (or a Unix command). We want to create a program module named `hello`, so we enter (let `>>` be the prompt of the MOCKA system):

```text
>> i hello
```

If a source file with the name `hello.mi` already exists in the actual working directory, this source file would be loaded into the editor. In our example we assume that there is no such file, so the editor is loaded with the newly created empty file. You can now type in a Modula-2 program, e.g.:

```modula2
MODULE hello;
FROM InOut IMPORT WriteString, WriteLn;
BEGIN
  WriteString("hello world");
  WriteLn;
END helo.
```

The last line of this program contains a misspelt `hello`. After having typed in this program, leave the editor. You are then back in the MOCKA system and you can compile the program module by typing:

```text
>> c hello
```

The compiler detects the error and generates a listing which is loaded into the editor:

```text
@ LISTING
MODULE hello;
FROM InOut IMPORT WriteString, WriteLn;
BEGIN
  WriteString("hello world");
  WriteLn;
END helo.
@   ^
@ Col 5: module identifiers do not match
```

You can find the position of an error message in the listing by searching for the character in the first column of the first line of the listing. If you are using the `vi` editor invoked by the standard edit script you may just type `v` to move to the next error message in the listing. Correct the error, by changing `helo` to `hello`.

Let us assume this was the only error, so no further corrections are necessary. Leave the editor and resume the compilation by entering the empty command. After the compilation is finished an object file for the program module `hello` exists. To create an executable program, enter:

```text
>> p hello
```

The binder links the object files, in this case the object files of the program module `hello`, and the module `InOut`, the root module (not visible to the user), and the runtime system. Execute the created program by entering:

```text
>> hello
```

It should be noted that the above `c hello` command was redundant, because the make facility would have detected that there was no object file for `hello` when the `p hello` command was entered, and therefore would have invoked the compiler automatically.


## Appendix B : Using the Make Facility

In this example we explain the usage and effects of the make facility implemented in the MOCKA system.

In Modula-2, a definition module imported by a compilation unit must have been compiled previously. A definition module must be compiled before its corresponding implementation module. The recompilation of a definition module invalidates the corresponding implementation module and all units importing that module. Recompilation of an implementation or program module invalidates no other units, but the program has to be linked again. Invalidated compilation units must be recompiled in an order corresponding to the dependencies between those units. The dependencies are introduced through imports. The make facility computes those dependencies and initiates the necessary recompilations automatically.

To illustrate the behaviour of the make facility let us consider a sample program consisting of several compilation units. Beyond the purpose to introduce module dependencies the sample program has no meaning (so the sources contain neither declarations nor statements). The sources of the sample program are:

```modula2
DEFINITION MODULE black;
END black.

IMPLEMENTATION MODULE black;
END black.

DEFINITION MODULE brown;
END brown.

IMPLEMENTATION MODULE brown;
END brown.

DEFINITION MODULE blue;
IMPORT black;
END blue.

IMPLEMENTATION MODULE blue;
END blue.

DEFINITION MODULE green;
END green.

IMPLEMENTATION MODULE green;
IMPORT black;
IMPORT brown;
END green.

MODULE red;
IMPORT blue;
IMPORT green;
BEGIN
  (* ... *)
END red.
```

Figure 1 shows the dependency graph of the sample program (forget about the thin entities for the moment). Compilation units are represented as boxes. The box representing an implementation module is partially hidden by the box representing the corresponding definition module. This means that the declarations made in a definition module are visible in the corresponding implementation module and therefore a dependency is introduced implicitly. Explicit import is represented by arrows. E.g., an arrow from the box representing the implementation module `green` to the box representing the definition module `black` means that the implementation module `green` imports module `black`.

```text
          +-------+

          |  red  |
          +-------+
           /     \
          v       v
    +-------+   +-------+

    | blue  |   | green |
    +-------+   +-------+
        |        /     \
        v       v       v
      +-----------+   +-------+

      |   black   |   | brown |
      +-----------+   +-------+
                          |
                          v  (added later)
                      +-------+

                      | white |
                      +-------+
```

*Figure 1: Module dependencies of a sample program*

Each implementation module depends on the corresponding definition module. The implementation module `green` depends on the definition modules (symbol files) of `black` and `brown`. The definition module `blue` (and because of the transitivity the corresponding implementation module either) depends on the definition module `black`. The program module `red` depends directly on the definition modules `blue` and `green`, and (because of the transitivity) on `black` and `brown`. Suppose that the actual working directory contains all the sources of the sample program. The corresponding symbol and object files are not present neither in the working directory nor in one of the libraries nor in the system library. So the invocation of the MOCKA system

```sh
$ mocka
```

and the specification of the goal

```text
>> p red
```

results in the compilation of each unit that is part of the sample program in an order computed automatically. Note that there are several orders possible, e.g.

* definition module `green`
* definition module `brown`
* implementation module `brown`
* definition module `black`
* implementation module `black`
* implementation module `green`
* definition module `blue`
* implementation module `blue`
* program module `red`.

After completion of compilation and binding an executable program named `red` exists.

During the further development of the program modules will be modified, e.g. the definition module `black`:

```text
>> d black
```

Modify `black.md`, e.g. by insertion of

```modula2
CONST c = 0;
```

After leaving the editor the program is no longer consistent, because the still existing symbol file of `black` is the result of the compilation of an older version of definition module `black`. The implementation module `black` is invalidated, and also the definition module `blue` and the implementation module `green`. Furthermore, the transitive closure of invalidated modules contains the implementation module `blue` and the program module `red`, because they depend on modules that were invalidated. So, resuming of processing (enter the empty command) will lead to recompilation of

* definition module `black`
* implementation module `black`
* implementation module `green`
* definition module `blue`
* implementation module `blue`
* program module `red`

e.g. in this order.

During the development of a program system it often happens that new modules have to be incorporated, in our example the module `white`:

```modula2
DEFINITION MODULE white;
END white.

IMPLEMENTATION MODULE white;
END white.
```

Let the implementation module `brown` import objects exported by `white`, thus insert `IMPORT white;`; Figure 1 (now including the thin entities) illustrates the new situation.

Resuming of processing will start the compilation of the definition and implementation module `white` (because neither symbol nor object file for `white` existed before) and the recompilation of the implementation module `brown`, because the source was modified and therefore the corresponding object file has become invalid.


## Appendix C: Example 3: Foreign Modules

The example presented here gives an idea how foreign modules can be used to access procedures not written in Modula-2. The example implements (parts of) a simple numeric I/O based on the C library. Let us consider the following C source:

```c
/* implementation NumericIO.c */
void WriteCard (unsigned long card)
{
  printf("%d", card);
}

void WriteLn ()
{
  printf("\n");
}

void WriteCardArray (unsigned long cardarr[], int high)
{
  while (high >= 0) {
    WriteCard(cardarr[high--]);
    WriteLn();
  }
}
```

The Modula-2 declarations of those C functions are contained in an FFI module say with the name `NumericIO.def`:

```modula2
DEFINITION MODULE NumericIO <*FFI="C"*>;
  PROCEDURE WriteCard (c : CARDINAL);
  PROCEDURE WriteLn ();
  PROCEDURE WriteCardArray (VAR a : ARRAY OF CARDINAL);
END NumericIO.
```

Note how parameters are passed. MOCKA passes an open array as address and last index (`= HIGH(a)`). This has to be considered in `NumericIO.c`, where `WriteCardArray` has an additional parameter `high`. To use the `FOREIGN MODULE NumericIO.def` you just have to compile the C source file and place the resulting object file in a path where MOCKA looks for it (the current directory or directories specified by the `-d` or `-D` option).

The command sequence might look like this:

```sh
cc -c NumericIO.c
```

You can now use the module `NumericIO` like an ordinary MOCKA module.

---

## Appendix D : A System Installation

The options can be used to embed the MOCKA system into various environments. An example is given here that usually fits into each Unix environment. Note that pathnames and command arguments might differ from system to system.

Let the executable code of the MOCKA system be contained in the file `/usr/local/lib/mocka/sys/mocka64`. The Unix shell script `mocka` that invokes the MOCKA system with default parameters could look like this:

```sh
MOCKADIR=/usr/local/lib/mocka
COMPILER=mocka64
export MOCKADIR
\(MOCKADIR/sys/\)COMPILER \
  -link \$MOCKADIR/sys/link \
  -edit \$MOCKADIR/sys/edit \
  -list \$MOCKADIR/sys/list \
  -asm \$MOCKADIR/sys/asm \
  -syslib \$MOCKADIR/lib \
  -index \
  -range \
  \$*
```

The link script is contained in the file `$MOCKADIR/sys/link` and could contain the shell script:

```sh
program=\(1 ; shift ; modules="\)*"
/bin/ld \
  -g \
  -o \$program \
  /usr/lib/crt0.o \
  \(MOCKADIR/sys/M2RTS.o \)modules \
  -lc
```

`/bin/ld` contains the system linker `ld`, `/usr/lib/crt0.o` the C runtime system, `M2RTS.o` the root module generated by the MOCKA binder (and deleted immediately after linking is finished), the shell variable `$program` contains (during execution of the script) the name of the executable object file to be created by the linker, the shell variable `$modules` contains the names of the object files of the modules that constitute the program. `-g` and `-lc` are arguments for the system linker `ld`.

The edit script is contained in file `$MOCKADIR/sys/edit` and could contain the shell script:

```sh
vi \$1
```

The file `vi` contains the system editor that is invoked when a `d` or `i` command is entered in session mode.

The list script is contained in file `$MOCKADIR/sys/list` and could contain the shell script:

```sh
\$MOCKADIR/sys/Lister \$1
vi LISTING
\$MOCKADIR/sys/Unlister \$1
```

The file `$MOCKADIR/sys/Lister` contains the listing generator that is invoked during session mode if errors are detected during a compilation. The listing generator merges the source file and the file containing the error messages (file `modulename.md_errors` resp. `modulename.mi_errors` located in the actual working directory) and generates the listing file `LISTING` (also located in the actual working directory). The editor stored in file `vi` is invoked with the listing file so that the errors can be corrected in the listing. Afterwards the unlister contained in file `$MOCKADIR/sys/Unlister` removes the error messages from the listing file and copies the listing to the source file.

---

## Appendix E : Use of Compiler Pragmas in a Source Program

The following example shows how to use compiler pragmas to control special aspects of compilation. It should be noted that pragmas should be used very carefully.

The first pragma enables code generation for runtime range checking for the whole compilation unit, because the pragma is declared at level 0. Therefore, range checking is enabled for the module body and the body of `p1`. The second and third pragma make the first pragma inefficacious and disable range checking in `p2` and `p3`. The fourth pragma makes the third pragma inefficacious, so range checking is enabled for the body of `q1`.

```modula2
MODULE PragmaDemo;
<*mocka.option=range*>   (* 1st pragma *)
VAR x: CARDINAL; y: INTEGER;

PROCEDURE p1;
BEGIN
  x := y;                (* => range check *)
END p1;

PROCEDURE p2;
<*mocka.option=norange*> (* 2nd pragma *)
BEGIN
  x := y;                (* => no range check *)
END p2;

PROCEDURE p3;
<*mocka.option=norange*> (* 3rd pragma *)
  PROCEDURE q1;
<*mocka.option=range*>   (* 4th pragma *)
  BEGIN (* q1 *)
    x := y;              (* => range check *)
  END q1;
BEGIN (* p3 *)
  x := y;                (* => no range check *)
END p3;

BEGIN (* PragmaDemo *)
  x := y;                (* => range check *)
END PragmaDemo.
```

---

## References

* **[Kow18]** Benjamin Kowarsch. *On the Maintenance of Classic Modula-2 Compilers*. arXiv:1809.07080 [cs.PL], September 2018. DOI: `10.48550/arXiv.1809.07080`. Available at: <https://arxiv.org/abs/1809.07080>
* **[Wir85]** Niklaus Wirth. *Programming in Modula-2*. Springer Verlag, Berlin, Heidelberg, New York, Tokyo, third, corrected edition, 1985.

---

[« Chapter 9 : Utilities](MOCKA-Manual-9-Utilities) | [Table of Contents](Home)


---
