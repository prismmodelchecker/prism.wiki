# PRISM Developer Resources

[PRISM](http://www.prismmodelchecker.org)
and [PRISM-games](http://www.prismmodelchecker.org/games)
are open-source software and we encourage developers to adapt and extend them.

Here, we collate information and resources for developers of these tools, or of code that extends/connects to them.

If you have questions or want to discuss issues relating to PRISM/PRISM-games development, please use the [PRISM developers forum](http://groups.google.com/group/prismmodelchecker-dev) on Google Groups first. For anything else, please email [Dave Parker](https://www.cs.ox.ac.uk/people/david.parker/home.html) at david.parker@cs.ox.ac.uk.

## Source code

The source code for PRISM and PRISM-games can be found at:

* https://github.com/prismmodelchecker/prism
* https://github.com/prismmodelchecker/prism-games

These are the most up-to-date version of the code.
If you plan to extend/adapt them, create a fork from that repo.
Public releases (both binaries and source) are published on the
[PRISM download](http://www.prismmodelchecker.org/download.php)
and [PRISM-games download](http://www.prismmodelchecker.org/games/download.php) pages,
and also on the GitHub
[PRISM releases](https://github.com/prismmodelchecker/prism/releases)
and [PRISM-games releases](https://github.com/prismmodelchecker/prism-games/releases) pages.

The [prism-api](https://github.com/prismmodelchecker/prism-api) repo
contains examples of how to connect to PRISM programmatically:

* https://github.com/prismmodelchecker/prism-api

## Compilation

The manual has [PRISM installation instructions](http://www.prismmodelchecker.org/manual/InstallingPRISM/Instructions)
and there are some [extra PRISM-games installation instructions](http://www.prismmodelchecker.org/games/installation.php).

In short, you need GNU make, a C/C++ compiler (e.g. gcc/g++) and a Java Development Kit (version 9 or above).
And, from within the downloaded PRISM distribution, compilation should just require:

```
cd prism && make
```

These scripts install required packages and compile PRISM on a fresh install/VM for various OSs:

* [`prism-install-ubuntu`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-ubuntu)
(and for PRISM-games: [`prism-install-ubuntu`](https://raw.githubusercontent.com/prismmodelchecker/prism-games/master/prism/etc/scripts/prism-install-ubuntu))
* [`prism-install-fedora`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-fedora)
(and for PRISM-games: [`prism-install-fedora`](https://raw.githubusercontent.com/prismmodelchecker/prism-games/master/prism/etc/scripts/prism-install-fedora))
* [`prism-install-windows.bat`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-windows.bat)/[`prism-install-cygwin`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-cygwin)
(and for PRISM-games: [`prism-install-windows.bat`](https://raw.githubusercontent.com/prismmodelchecker/prism-games/master/prism/etc/scripts/prism-install-windows.bat)/[`prism-install-cygwin`](https://raw.githubusercontent.com/prismmodelchecker/prism-games/master/prism/etc/scripts/prism-install-cygwin))

Useful one-liners for clean installs. Linux (Unbuntu):
```
/bin/bash <(curl -fsSL https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-ubuntu) --nobuild
```
Windows (in a Command Prompt and Cygwin shell respectively:
```
"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -Command "wget -Uri https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-windows.bat -Outfile prism-install-windows.bat" && cmd /K .\prism-install-windows.bat
```
```
/bin/bash <(curl -fsSL https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-cygwin) --nobuild
```

## Dependencies

PRISM uses various libraries, but aims for the install to have minimal pre-requisites
so these libraries are generally built from source at compile time or are
included in binary form for various OSs.

* **CUDD**: PRISM needs (a customised version of) the [CUDD](http://vlsi.colorado.edu/~fabio/CUDD/) library for BDDs and MTBDD.
This is in `../cudd` and is compiled by the main build process.
The [CUDD repo](https://github.com/prismmodelchecker/cudd) is used to keep track of modifications made.

* **Java libraries**: PRISM uses various Java libraries, which are included, pre-compiled, as JAR files in the `lib` directory.
See [lib/README.md](https://github.com/prismmodelchecker/prism/blob/master/prism/lib/README.md) for a list of libraries and versions
and [this page](https://www.prismmodelchecker.org/other-downloads.php) for further details and links.

Several external libraries are contained in the `ext` directory, which are either compiled from source
or provided as pre-compiled binaries, and are copied to `lib` at compile time.
See [ext/README.md](https://github.com/prismmodelchecker/prism/blob/master/prism/ext/README.md) 
or [this page](https://www.prismmodelchecker.org/other-downloads.php) for version info.

* **lp_solve**: PRISM includes a modified version of [lp_solve](https://lpsolve.sourceforge.net/5.5/) and the lp_solve Java wrapper.
Modifications can be found in the main Git repo:
[lp_solve_5.5](https://github.com/prismmodelchecker/prism/tree/master/prism/ext/lpsolve55/src/lp_solve_5.5) and
[lp_solve_5.5_java](https://github.com/prismmodelchecker/prism/tree/master/prism/ext/lp_solve_5.5_java).
These are compiled by PRISM, called from the main Makefile,
except for Windows where pre-compiled binaries are included.

* **Z3**: PRISM-games includes the [Z3](https://github.com/Z3Prover/z3) solver by Microsoft Research,
and its Java interface, in the form of pre-compiled binary files.

* **Yices 2**: PRISM-games includes the [Yices 2](https://yices.csl.sri.com/) SMT solver and its [Java interface](https://github.com/SRI-CSL/yices2_java_bindings), in the form of pre-compiled binary files (we statically include [GMP](https://gmplib.org/)). Notes on compilation are in [`ext/yices/README.md`](https://github.com/prismmodelchecker/prism-games/tree/master/prism/ext/yices/README.md).

* **PPL**: PRISM-games includes the [Parma Polyhedron Library](https://www.bugseng.com/parma-polyhedra-library) (PPL) including its Java interface, in the form of pre-compiled binary files (we statically include [GMP](https://gmplib.org/)). Notes on compilation are in [`ext/ppl/README.md`](https://github.com/prismmodelchecker/prism-games/tree/master/prism/ext/ppl/README.md), and a version modified for easier building is in the [PPL repo](https://github.com/prismmodelchecker/ppl).

## Branches and merging

For the [main PRISM repo](https://github.com/prismmodelchecker/prism),
we use a linear git history, rebasing rather than merging when
feature branches are incorporated. There is no specific policy
for retaining/updating the timestamps of the original commits.

The [PRISM-games repo](https://github.com/prismmodelchecker/prism-games)
is periodically updated to incorporate updates from the main PRISM repo.
This is done via merging, not rebasing, since some parts of the codebase have diverged a little.

The [prism-ext](https://github.com/prismmodelchecker/prism-ext) repo
is used for hosting public snapshots (e.g. for tool competitions)
or publicly released extensions (e.g. [PRISM-pomdps](https://github.com/prismmodelchecker/prism-ext/tree/pomdps), before it was integrated to the [main repo](https://github.com/prismmodelchecker/prism)).

## Parsers

The (modelling and property) languages in PRISM are processed using
parsers generated by [JavaCC](https://javacc.github.io/javacc/downloads.html).
We use version 7.0. You do not need this to build a normal version of PRISM,
only if you have made your own modifications to the parsers.
(In that case, note that `make parser` re-compiles _just_ the parser code)
