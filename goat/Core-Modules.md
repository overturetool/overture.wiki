Core Architecture Overview:
---

The core modules are written in pure Java and all their dependencies are
managed exclusively through Maven. This makes building and working on them a
fairly straightforward process (see [[this link|Maven-Survival-Guide]] for some quick Maven
instructions).

Fundamentally, all modules are built around the Abstract Syntax Tree (``AST``).
The ``AST`` is an in-memory representation of the VDM model being worked on.
The ``Parser`` is responsible for reading a VDM source and constructing its
tree.  The ``Type Checker`` is responsible for validating a tree. Practically
all use cases for Overture involve a type checked AST. However, most modules
should not need to should not need to interact with the ``Parser`` nor the
``Type Checker`` (but see further below) but rather have a type checked AST
provided to them. The task of constructing this AST should fall to an overall
core module and only comes into play when interacting with the user. For
example, the ``interpreter`` should only concern itself with executing an ATS.
How that AST came to be is of no importance.


The following figure shows an overall of the modules and their
interdependencies. It does not match the Maven modules on a 1 to 1 basis since
it groups a few of them (for example ``Combinatorial Testing`` represents 2
Maven modules). But it should give you a good idea of the overall architecture of the
Overture core. If you're curious, [here](goat/figures/coredeps.png) is the whole
thing.

![Core Modules Architecture](goat/figures/idarch.png)

Each module is explained below but here are some notes that should jump out at
you:

* Most modules interact only with the AST (either to build/analyze it) and with
  the
* The ``Test Framework`` consists of some utility methods to use VDM sources as
  inputs and XML files as results. Most modules use it for testing, as
  expected.
* ``Command Line``  and ``GUI Builder`` are isolated because they are not
  really modules in the same sense as the rest. The ``Command Line`` is just a
  bash script to wrap the core jars and the ``GUI Builder`` is an externally
  developed VDM tool that we bundle with Overture
* A few of the plug-in modules need to interact with each other:
** The ``POG`` uses the ``Pretty Printer`` to format its output 
** ``Combinatorial Testing`` uses the ``Interpreter`` to execute the generated 
tests.

While the current architecture is a significant step up from previous efforts,
there are still some problems. The biggest issue is a lack of an overall
module to coordinate the work between the various plug-ins. This is the reason
why several plug-ins depend on each other. This issue occurs primarily when
exposing functionality to the user. It is significantly less relevant on the
IDE side where this kind of coordination code exists. But on the core side
the lack of a coordinator introduces several additional dependencies that are
not really needed.




Visitors:
---

Almost all Overture modules need to to interact with the ``AST``. However,
direct interaction with the tree is **highly discouraged**. This should be
done with the visitor pattern. The ``AST`` contains a series of abstract
visitors and interfaces that can be subclassed as necessary. See the 
[[Visitor Guide|Visitor-Guide]] for details of how to build and use visitors.
 

Assistants:
---



Module List:
---


###### A note on testing


###### Another note on documentation

