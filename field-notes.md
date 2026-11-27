# Sudoku App Maintenance Field Notes

- Ran using IntelliJ Idea IDE
- IDE puts a play button beside classes with a main method and readme from
creator said to start in View, and App class in view had the play button, so
it was easy to locate that as the entry point of the program.

- Built program using Maven. Already setup from previous assignments
- Java and JDK listed in creator's readme
- Encountered an error during build for the java version and sdk incompatibility,
so I'll update project settings
- Downloaded JDK ms-25 with sdk set to default to be compatible with java source version 20
- ms-25 didn't work. tried oracle 25 with sdk set to 20 to match source version
- ms-25 actually works, problem was the jdk set for ModelProject (aka the Model package)
- set jdk to oracle's open jdk 20, and it worked for the target bytecode version of 20 which was set for all modules originally