This pages describes the Overture test framework and how to use to write new tests and work with existing ones. The framework is located in `core/testing/framework`. The code is reasonably documented so take a look. Sample tests are also available at `core/testing/samples`

Framework Overview
---

The test framework has two guiding design principles:
* Minimize the amount of test code developers have to write by automating common tasks and providing opinionated defaults.
* Provide a standard workflow for all tests that can be used by most modules for most of their testing.

The framework works predominantly with parameterised tests. You define the basic behavior of the test and the test is repeated multiple times, with a parameter input every time. Parameters are defined by test writers. In Overture, they are almost always VDM sources. 

The workflow for a test is:
# grab the source from its path
# parse and type-check it to make an AST
# process the AST to produce some result (proof obligations, interpreter results, generated code...)
# compare the produced result against a previously stored one


* All tests meant to be parameterised (test w/ multiple sources as inputs).
* Standard workflow for all tests.
* 3 versions: Standard, FineGrain and Externals
* Some utility stuff (ParseTfFacade, etc.)


Working with existing tests
---
* how to add new inputs for existing tests;
* how to use external input files when testing (via property)
* how to inspect test failures and update results.


Writing new tests
---
* how to write a new test;
* how to write tests that use the external inputs;
