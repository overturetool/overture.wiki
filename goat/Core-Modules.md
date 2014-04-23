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


The following figure shows an overall view of the modules and their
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
 * The ``POG`` uses the ``Pretty Printer`` to format its output 
 * ``Combinatorial Testing`` uses the ``Interpreter`` to execute the generated 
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

The base functionality of most modules is implemented as a series of visitors.
For, example the ``Type Checker`` consists of visitors that 


Assistants:
---

Assistants are responsible for providing generic functionality that is required
in multiple situations and that (for various reasons) cannot be implemented
directly as a visitor. Once created, assistants are typically invoked from
within a visitor as necessary. See the [[Assistant Guide|Assistant-Guide]] for
more information on assistants.



Module List:
---

#### Command Line
Consists of 2 very simple scripts (bash and bat) to run the command line
version of Overture. These scripts essentially wrap the call to the main
Overture jar. They are not actually connected to any of the modules so their
influence on the architecture is none. Still, they are mentioned for
completeness' sake.

#### GUI Builder
This is an externally developed that is currently being bundled together with
Overture.  This module also has no impact on the Overture architecture.


#### AST
This is the central module of Overture. The ``AST`` module provides a series of
classes that implement a AST for VDM. It consists mainly of node classes (the
``INode`` hierarchy) that represent the nodes of the tree and a series
of abstract visitors that can be subclassed in order to implement new
functionality visitors. Both the nodes and visitors are generated automatically 
with the ASTCreator tool from a specification file.

In addition to the auto-generated classes, there are several utility and 
support classes. The most notable are:

* `AstFactory`, as the name implies, provides a factory for constructing most
nodes in the tree. If you need to construct nodes for some reason, you are
strongly encouraged to use this.
* Assistants providing a series of generic functionalities.
* Lex classes providing an implementation of the various kinds of tokens
present in a VDM grammar.


As for the tree itself, it is very large and complex (around 300 nodes). This
is because VDM itself is a rather large language (3 dialects) with a lot of
syntax and the Overture tree follows the grammar very closely, on a practically
1-to-1 basis.  As such the best way to familiarize yourself with the tree is to
study the VDM grammar, available in the VDM language manual that ships with
Overture (it can also be found in the `documentation` folder of the
repository).




#### Test Framework
#### Parser
#### Typechecker
#### Pretty Printer
#### POG
#### Combinatorial Testing
#### Code Generator
#### Interpreter
#### ProB Solver




###### A note on testing


###### A note on documentation

