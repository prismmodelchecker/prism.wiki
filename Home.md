# PRISM Developer Resources

[PRISM](http://www.prismmodelchecker.org) is open-source software and we encourage developers to adapt and extend it.

Here, we collate information and resources for developers of PRISM, its extensions or code that connects to it.

If you have questions or want to discuss issues relating to PRISM development, please use the [PRISM developers forum](http://groups.google.com/group/prismmodelchecker-dev) on Google Groups first. For anything else, please email [Dave Parker](http://www.cs.bham.ac.uk/~parkerdx/) at d.a.parker@cs.bham.ac.uk.

## Source code

The source code for PRISM is here:

* https://github.com/prismmodelchecker/prism

If you plan to extend/adapt it, create a fork from that repo.
This is the most up-to-date version of the code.
Public releases (both binaries and source) are published on the
main PRISM [download page](http://www.prismmodelchecker.org/download.php)
and the source code versions are also available as
[GitHub releases](https://github.com/prismmodelchecker/prism/releases).

The manual has [installation instructions](http://www.prismmodelchecker.org/manual/InstallingPRISM/Instructions).
These scripts for setting up PRISM on a fresh OS/VM are also useful:

* [`prism-install-ubuntu`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-ubuntu)
* [`prism-install-rhel`](https://raw.githubusercontent.com/prismmodelchecker/prism/master/prism/etc/scripts/prism-install-rhel)

The [prism-api](https://github.com/prismmodelchecker/prism-api) repo
contains examples of how to connect to PRISM programmatically:

* https://github.com/prismmodelchecker/prism-api

The source code for [PRISM-games](http://www.prismmodelchecker.org/games) is here:

* https://github.com/prismmodelchecker/prism-games

The latest code from the main PRISM repo is merged into this periodically.

## Branches and merging

For the [main repo](https://github.com/prismmodelchecker/prism),
we use a linear git history, rebasing rather than merging when
feature branches are incorporated. There is no specific policy
for retaining/updating the timestamps of the original commits.

The [PRISM-games repo](https://github.com/prismmodelchecker/prism-games)
is periodically updated to incorporate updates from the main PRISM repo.
This is done via merging, not rebasing, since some parts of the codebase have diverged a little.

The [prism-ext](https://github.com/prismmodelchecker/prism-ext) repo
is used for hosting public snapshots (e.g. for tool competitions)
or publicly released extensions (e.g. [PRISM-pomdps](https://github.com/prismmodelchecker/prism-ext/tree/pomdps), before it was integrated to the [main repo](https://github.com/prismmodelchecker/prism)).

The [CUDD repo](https://github.com/prismmodelchecker/cudd) is used to keep track of the modifications
we have made to the [CUDD](http://vlsi.colorado.edu/~fabio/CUDD/) (MT)BDD library.


