Core Architecture Overview:
---

The core modules are written in pure Java and all their dependencies are
managed exclusively through Maven. This makes building and working on them a
fairly straightforward process (see [[this link|Maven-Survival-Guide]] for some quick Maven
instructions).

Fundamentally, all modules are built around the Abstract Syntax Tree (``AST``). The
``AST`` is an in-memory representation of the VDM model being worked on. The
``Parser`` is responsible for reading a VDM source and constructing its tree.
The ``Type Checker`` is responsible for validating a tree. Practically all
use cases for Overture involve a type checked AST so the workflow is almost
always: parse -> ast -> type check -> ast.

Most modules do not need to interact with the ``Parser`` nor the ``Type
Checker`` (but see below).



Visitors:
---

Almost all Overture modules need to to interact with the ``AST``. However,
direct interaction with the tree is **highly discouraged**. This should be
donel with the visitor pattern. The ``AST`` contains a series of abstract
visitors and interfaces that can be subclassed as necessary. See the 
[[Visitor Guide|Visitor-Guide]] for details of how to build and use visitors.
 

Assistants:
---



Module List:
---


###### A note on testing


###### Another note on documentation

