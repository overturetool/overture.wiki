This page gives a brief overview of the architecture of the Overture platform.


Overture is divided into two main sets of modules:
* Core Modules implement and provide the various functionalities of the tool
* IDE Modules are responsible for the User Interface and are heavily based on plug-ins.

And right here we run into our first occurrence of fuzziness. In theory, the two sets
of modules enforce a strong separation of concerns. However, the modules in these
sets do not always obey this policy 100%. There are exceptions. Some justified, 
some less so.

First, there is a module in the core set (`commandline`) that explicitly
handles user interface. There are 2 reasons why the `commandline` is in the 
set core module: first, the IDE modules are all interconnected and combine to
provide the Overture Integrated Development Environment, hence their name. The 
`commandline` is not a part of the IDE. Furthermore, all the IDE modules are 
configured and managed through [Tycho] [1]


[1]: http://eclipse.org/tycho/



TODO:
-----
* doc and test information
* The rest...
