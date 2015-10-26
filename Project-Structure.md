This project uses the Maven project structure, a standard built for programs of all sizes. It's a proven formula, but it can come off as over-complicated. This document explains the Maven project structure in the context of this project.

###Modules
Maven projects are made up of modules. Modules are standalone programs or libraries. It's common in large code bases to split functionality up into these modules, but for the sake of this project, that's unnecessary. As of this writing, the project contains only one module: client. The client is the program users run in order to play Monopoly. We may never have another module, but if we do, it might be the server for online play or maybe a large bit of functionality that we want to split into a library.

###Directory Structure
Maven modules have a large, sprawling directory structure. It can be kind of tough to know where to put things. Ours looks like this:
```
myModule
+--src
   +--main
   |  +--resources (non-code resources, like images and config files, go here)
   |  +--java
   |     +--io
   |        +--github
   |           +--ser215-team11
   |              +--monopoly
   |                 +--client (regular code goes here)
   +--test
      +--resources (non-code resources for testing go here)
      +--java
         +--io
            +--github
               +--ser215-team11
                  +--monopoly
                     +--client (tests go here)
```
Why all the nested directories? These are here to reflect Java package naming conventions. Java packages are named with their domains ending with the project name. In our case, our website is `SER215-Team11.github.io`, our overarching project name is `monopoly`, and our module name is `client`, so our package name is `io.github.ser215_team11.monopoly.client`.

Maven projects are split into two pieces, regular code and testing. Maven projects are also designed to contain more than just Java code, so we have to specify when we're using Java. So there is a method to this madness.