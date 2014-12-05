*Once you have built Overture (see [[Checkout and Build Overture]]), you need to setup your development. This guide tells you how.*

TOC
---
1. [Initial Setup](Eclipse-Setup#initial-setup)
1. [How to import projects](Eclipse-Setup#how-to-import-projects)
1. [Which projects to import](Eclipse-Setup#which-projects-to-import)
1. [Organizing projects](Eclipse-Setup#organizing-projects)
1. [Troubleshooting](Eclipse-Setup#troubleshooting)


Initial setup
---
The first step is to ensure you have Eclipse properly configured. Overture requires that a few Ecipse plugins be installed so we will set those up first.

1. If you haven't already, download and install Eclipse 4.3, available at http://www.eclipse.org/downloads. 
* Start Eclipse and go to `Help` ==> `Install New Software...`. From there,
  install the plugins below. All plugins are installed from the update site for
  the downloaded version of Eclipse
  `(http://download.eclipse.org/releases/"version name")`.
 1. m2e - Maven Integration for Eclipse. Note that Eclipse Luna (4..4.1) already has this plugin installed
 * UML2 Extender SDK *(optional. Only needed to work on the VDM-UML plugin)*
 * Graphical Editing Framework GEF SDK *(also optional. Only needed to work on the RT Trace Viewer plugin)*


![Installing the m2e plugin](devguides/figures/eclipsesetup/m2einstall.png)
![Plugin instalation confirmation](devguides/figures/eclipsesetup/pluginsconfirmed.png)

How to import projects
---
We are now ready to import Overture into Eclipse. Once again, make sure Overture is built.

 1. Go to `Files` ==> `Import...` and select `Maven` / `Existing Maven
 Projects`
 * Browse to the Overture source code location
 * Select the projects to import.
  * Only import leaf projects of the tree. The roots are used to group other
    projects in the maven build.
  * Do not import any project under `features`. They are only used for build
    configuration purposes.

Note that during the import process, you may have to install additional maven connectors. 

![Installing additional maven connectors](devguides/figures/eclipsesetup/connectors.png)

Which projects to import
---
We have already said that you should not import root or feature projects. Even
discounting these, Overture has many projects (57 at the time of this writing).
You probably do not want to import them all and you certainly don't need them.

Here are a few recommendations of which projects to import.

* Core Projects:
 * `ast`, `parser` and `typechecker`. These 3 provide the basic
   functionality of constructing and validating ASTs representing VDM models.
 * `testframework` or the projects under `testing`. These are the test
   frameworks for Overture (the first one is deprecated). You should
   test your work... 
 * Additional core projects such as `pog`, `interpreter`, etc. are mostly
   independent of each other and should be interpreted on a per-need basis.
* IDE Projects:
 * Unlike the core projects, IDE projects solve their dependencies through
   Eclipse so you will need to import a larger set of projects: the ones you
   want to work on and the ones that satisfy their dependencies.
 * `core`, `ui`, `builders.vdmj`, `parsers.vdmj`. These projects provide
   essential functionality that most other projects depend on. You almost
   always need them.
 * The dialect projects: `core`, `ui` and `debug` under `vdmsl`, `vdmpp` and
   `vdmrt`. These projects provide basic functionalities (such as editor and
   debugger support) for each dialect. Import them depending on your dialect
   needs.
 * `product` and `platform` are necessary for running Overture in debug
   mode from withing Eclipse.
 * plugin projects such as `poviewer` or `uml2` should be imported on a per
   need basis. 

![Selecting leaf projects](devguides/figures/eclipsesetup/importselect.png)

Organizing Projects
---

Due to the sheer number of projects in Overture, it's recommended you use
Eclipse working sets to organize them. Here is a suggested setup:

* Core Primary: any core projects you are directly working on
* Core Secondary: test frameworks and infrequently used core projects 
* IDE Primary:  any IDE projects you are directly working on
* IDE Secondary: `product`, `platform` and other infrequently used IDE projects 
* IDE Dependencies: IDE projects used only to satisfy dependencies


Troubleshooting
---


