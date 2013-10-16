
New VDM Interpreter
-------------------
Replace (maybe?) the current Quick Interpreter with a ghc-style interpreter. The user loads 1 project and all of it's definitions become available. This would be helpful for rapid prototyping style development. A command-line history would be sweet.


New Debugging Features:
-----------------------
* Set break points that will suspend threads at permission predicates.
* Inspect the value of history counters during debugging. 
* Use the debugging expression evaluator for all kinds of expressions.  
** For example, evaluating the expression `dom someMap` currently yields `set` instead of actually what is contained in the set. 
* etc.


Improve RT-Trace Viewer
-----------------------
A series suggestions by the original plug-in authors. Need to check with them on availability to supervise this task.

* A total overview of events for easy 
* Make "Move Next" and "Move Previous" jump to next/previous visible event instead of "Next" in terms of time.
* The generated conjecture file should be placed in same folder as the .rtbin file.
* The generated conjecture file should contain additional information which will enable a more precise placement of the conjecture violation circle in the RT log viewer. Preferably by supporting the concepts of relative time and absolute time like in the NextGen data structure.  This makes it possible to infer the order of events happening at the same point in time.  
* Maybe the best solution for conjectures would be to integrate the functionality with the NextGen data structure?  
* Change "jump in time" model. Currently we draw/parse everything for all CPUs when a new time in the future is selected.  Introduce some sort of history model to save object states when they have been parsed. 
* Refactor TraceFileRunner to move event-parsing (sorting of CPUs etc.) out.  
* Refactor eventhandler base to move conjecture handling out.  
 * Cleanup "update CPU" hack in TraceFileRunner. 


AST-Creator generates documentation
---------------
It should be possible to write javadoc content for the nodes of the ast.

ASt creator should be extended in a way that allows users to write the javadoc 
content for each node in seperate files and then point to that documentation in
the main ast definition file. 



Generic Fixing
--------------
Some features need to be improved:
* Code Coverage Coloring


More to come...
