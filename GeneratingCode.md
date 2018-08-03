# Generating code

Once you have modeled your system using the WEMF language, you are ready to generate some code!

WEMF-MDA works with the [Maven directory structure](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html). So it is assumed that source files (*.wemf) are located under `${projectDir}\src\main\resources`.

Files are also generated in a manner compatible to Maven (more on this later).

## Command line
You can generate code running the main method of the `WEMFCodeGen` class (I am assuming you know how to run a Java program).

Arguments of the main method are: `projectDir [-s] [-c] [-m] [-t]`
* **projectDir**: full path between double quotes
* **-s**: followed by list of source filenames (simple names, not full path)
* **-c**: followed by list of classifiers
* **-m**: followed by list of modules
* **-t**: followed by list of templates (relative path)

Lists are space separated. Ex.: `"/home/user/git/myproject" -s MyProject.emft -c EntityName -m spring -t spring/RestController.emft`.

The only required parameter is the project directory. 

## User interface
WEMF-MDA comes with a Java Swing application to ease the use of the command line. Just run the `WEMFCodeGenApplication` class, select a workspace location (parent folder of the project folder), select a project, and click the generate code button.
