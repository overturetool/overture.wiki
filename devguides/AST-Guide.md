*This page currently under construction.*

## TOC
1. [Introduction](Visitor-Guide#introduction)


Introduction
---
The AST is the primary data structure to operate on in Overture development.
Most things you do in Overture involve the AST. This guide provides a tour of
the AST, its structure and relevant details. It also relates the tree to the
the VDM language. Speaking of which, working knowledge of VDM is assumed. For
more about VDM, visit the [main Overture page](http://overturetool.org/).

General Hierarchy
---

The AST is a hierarchical structure. All nodes fall somewhere along the
hierarchy. It is composed primarily of interfaces and abstract classes defining
the kinds of nodes and their connections. At the bottom of the hierarchy lie
the concrete classes that correspond to the various versions of each node. The
figure below shows this hierarchy for a generic set of nodes.

![Top-level AST families](devguides/figures/astguide/generich.png)


At the top of hierarchy is the `INode` interface . This defines the common
behaviour of all nodes. The `Node` class is an abstract class providing default
implementations of all methods defined in `INode`. As we move down the tree,
it's the same thing: `PGen` is an interface defining the behaviour of all nodes
in the Gen family and `PGenBase` is an abstract class providing a default
implementation of the behaviour. The same is true for SSubGen, which defines
and provides default implementation for the behaviour of the sub-family.\* At
both P and S levels, we can have concrete classes that provide implementations
of specific nodes. However, there are no concrete nodes the top. Every concrete
node must inherit from a P or S base class. Also, there can be multiple of
levels of S families but there is only P level.

\* *For those wondering P stands for production and S stands for
sub-production, as in the grammar for the VDM language.*

In case the above was a bit confusing, here is a more specific example showing
a small excerpt of the tree, showing plus and times arithmetic expressions.

![Top-level AST families](devguides/figures/astguide/binexph.png)


Node Families
---
Broadly speaking the P families correspond to the various syntatical elements
of VDM. For example `PDefinition` corresponds to VDM definitions, `PExp`
corresponds to expressions and `PBind` corresponds to bindings. It's not worth
it to cover all the P families (there are 30 them) but here are some
of the more important ones:

![Top-level AST families](devguides/figures/astguide/topstruct.png)

* `PDefinition`: represents definitions, including classes, modules,
  operations, etc.. Generally speaking, whenever you have `name == definition`,
  you will have a corresponding pdef. As you'd expect this is a very
  large family: including sub-family interfaces, there are 44 subclasses
  of `PDefinition`.
* `PStm`: represents statements. Statements are present in the bodies of
  operations. Special attention is drawn to the block statement which allows
  you to compose multiple statements together.
* `PExp`: represents expressions, such numeric, quantified and set
  expressions. Expressions are are always present in the bodies of functions,
  in pre- and post-conditions and in invariants. They also occur in certain
  statements (e.g. the condition of an if-then-else statement is an
  expression).
* `PType`: an exception as it does not represent a syntactic element (VDM types
  definition are `PDefinition` nodes). `PType` nodes represent the type
  hierarchy of VDM and are used to encode type information directly in the AST.

Lex Tokens
---
We have already discussed `PType` nodes as an example of an AST node that does
not represent a syntactic element. There is another node family that does not
strictly correspond to syntax: the Lex Tokens. In fact, the tokens are not part
of the tree in the traditional sense (they are not part of the tree
specification file). Nonetheless, they are subclasses of `Node` and they're
part of any tree produced by the parser.  This family, defined by the
`IToken` interface and the `Token` abstract class, represents the various
lexical tokens produced by the lexer and fed to the parser. These nodes are
always attributes of other nodes in the tree. Their only use is when pretty-printing
the tree except for the `LexNameToken` which is used to identify names in the
tree (for lookups, disambiguations, etc.).

Important Notes
---
* Distinguish between children and graphs
* Importance of preserving the AST (clone a lot!)
* *weird* side-effects when setting new nodes 


AST Creator Specification
---
* how to use the AST specification file
* class hierarchy diagram for the AST (connect with visitor guide case priority section)

