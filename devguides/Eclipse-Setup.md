*Once you have built Overture (see [[Checkout and Build Overture]]), you need to setup your development. This guide tells you how.*

TOC
---
1. [Initial Setup](Eclipse-Setup#initial-eclipse-setup)


Initial Eclipse Setup
---
The first step is to ensure you have Eclipse properly configured. Overture requires that a few Ecipse plugins be installed so we will set those up first.

1. If you haven't already, download and install Eclipse 4.3, available at http://www.eclipse.org/downloads. 
2. Start Eclipse and


*Note: This guide was migrated from the original Overture wiki and is out of date. Updates to come.*

## Eclipse Setup
1. Download standard Eclipse v4.3+ available at [Eclipse.org]
2. Unzip and launch eclipse
3. Go to `Help->Install New Software...` and install the following from the update site for the downloaded version of eclipse (http://download.eclipse.org/releases/ "version name"):
  1. m2e - Maven Integration for Eclipse
  2. (optional) UML2 Extender SDK
  3. (optional) Graphical Editing Framework GEF SDK

### Other Recommended Plugins: 
* FindBugs Update site http://findbugs.cs.umd.edu/eclipse
* Sleak Update site http://www.eclipse.org/swt/updates/3.8 more info [here](http://www.eclipse.org/swt/tools.php)

## Overture Import into Eclipse
It is required that the tool have been build using maven as described at [the check out page](https://github.com/overturetool/overture/wiki/Checkout-and-Build-Overture)


Start Eclipse with Maven support and create a workspace. Then:

1. Open `Files->Import...` and then select `Maven/Existing Maven Projects`
2. Select the projects of interest to import. We recommend to '''only import the leafs of the tree''' to 
minimize the number of imported projects (the roots are empty projects anyway)

![](devguides/figures/800px-EclipseMavenImportProjects.png) 

Also keep in mind that there are multiple dependencies among projects so you must import a complete set of projects for the tool to compile in Eclipse.
 1. From the core projects, import the following: 
   * ast
    * parser
    * typechecker
    * any other desired projects and their dependencies. 
 2. From the ide projects, import the following:
    * core
    * ui
    * builders.vdmj
    * parsers.vdmj
    * vdmpp projects (core, ui, debug)
    * vdmrt projects (core, ui, debug)
    * vdmsl projects (core, ui, debug)
    * product
    * any other desired projects


There are many projects in Overture so it is worth it to organize them into Eclipse working sets. We recommend the following setup:
*core - All projects imported from <tt>/core</tt>
*features - projects in <tt> /ide/features</tt> 
*plugins - projects in <tt> /ide/plugins </tt>
*ide - the main ide projects mentioned above

## Troubleshooting
* The project configuration is out of sync.
 * This is fixed by selecting the project and using the context menu: `Maven->Update Project configuration`.
* Dependency errors such as `import cannot be resolved` , `Bundle cannot be resolved`, etc.
 * You have not imported all of a project's dependencies. Check the pom.xml files for the projects with errors and make sure you have imported all their dependencies.

<!-- imported from
http://wiki.overturetool.org/index.php/Development_Environment

http://wiki.overturetool.org/index.php/Building_the_Overture_Platform_in_Eclipse -->
