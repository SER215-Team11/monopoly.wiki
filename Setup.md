Before getting started, you'll have set up your development environment.

##Download Java
Since this is a Java project, you'll need to have the JDK installed to compile. The JDK can be downloaded and installed [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

##Download Git
####With Windows
[Github for Windows](https://desktop.github.com/) is a great program for working with Git projects hosted on Github.

####With Linux
Git should be available from your package manager of choice. The built-in `git gui` is a solid graphical program to help with common tasks. If it doesn't start, you may also have to install the `tk` package.

##Download Maven
Maven is our build manager. It lets us compile the project with a single command, manages dependencies, and handles unit testing.

####With Eclipse
[M2Eclipse](http://www.eclipse.org/m2e/) is an Eclipse plugin for Maven that makes working with the build manager easy. To install M2Eclipse, you need to add a software site in Eclipse. Instructions on doing this can be found [here](http://help.eclipse.org/mars/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/tasks-127.htm).

####With Windows in the Command Prompt
[Download Maven](https://maven.apache.org/download.cgi) as a zip file and extract it anywhere you choose. The zip file contains a `bin` directory, which includes the Maven executable files. You have to add this location to your PATH environment variable so the command prompt can find it. Instructions on how to do this can be found [here](http://windowsitpro.com/systems-management/how-can-i-add-new-folder-my-system-path).

####With Linux in the Terminal
Maven can be installed using the package manager of your choice. Everything should be set up from there.

##Clone the repository
Now that the environment is set up, it's time to pull down the repository. How you do this depends on the tool you are using.