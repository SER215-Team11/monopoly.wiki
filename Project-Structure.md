This project uses the Maven project structure, a standard built for programs of all sizes. It's a proven formula, but it can come off as over-complicated. This document explains the Maven project structure in the context of this project.

###Modules
Maven projects are made up of modules. Modules are standalone programs or libraries. It's common in large code bases to split functionality up into these modules, but for the sake of this project, that's unnecessary. As of this writing, the project contains only one module: client. The client is the program users run in order to play Monopoly. We may never have another module, but if we do, it might be the server for online play or maybe a large bit of functionality that we want to split into a library.

###Directory Structure
Maven modules have a large, sprawling directory structure that looks something like this:
```
myModule
+--src
   +--main
   |  +--java
   |     +--com
   |        +--myWebsite
   |           +--projectName
   |              +--myModule
   +--test
      +--java
         +--com
            +--myWebsite
               +--projectName
                  +--myModule
```