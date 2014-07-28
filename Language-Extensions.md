# Quick Guide: Language Extensions

In addition to contributing new plugins to Overture, you can also extend the VDM language itself. Each extension is its own thing so no guide can hope to cover them all. However, for language-based extensions
there are multiple steps that should be common to all extensions. These consists of actually getting your extended language to show up in the tool so you can then use it. This guide will help you do that.

Essentially, you have to:

1. extend the relevant grammar definitions
* add the new nodes to the AST
* extend the parser to process your new definitions
* extend the type checker to validate the definitions

At this point, your definitions should show correctly show up in the AST and you can use them for whatever purpose you want. Let's go through each of the above in depth. As an example, we'll add a new element to the language: a rely condition (keyword `rely`). This condition applies only to operations and has the same syntax as a post condition. Its use is related to concurrency but that's not terribly important right now.


### 1. Grammar Definitions
The VDM grammar is defined in the language manual (can be found in the documentation folder and also
ships as part of Overture). If you are extending the language, it's nice to define how exactly the extension looks like. It's enough to do this as a note. Simply copy the affected grammar and add your changes in **bold**. If you add entire new definitions to grammar, add them in regular font.

### 2. AST Extension

### 3. Parser Extension

### 4. Type Checker Extension





*Note: If you want your language extension to be become a part of the main tool, there is a formal process to submit modification request for VDM. This is handled by our friends at the [VDM language board](http://wiki.overturetool.org/index.php/Community_Process).*
