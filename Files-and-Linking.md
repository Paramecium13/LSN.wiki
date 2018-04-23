...


# Linking
Linking is used to access types and functions defined in another file. LSN files can be linked statically, at reification time, or dynamically, at load time from within the game. 

A file can be statically linked by using the '\#include' directive, followed by the name of the file to link. This instructs the reifier to load the file and include all its functions and types in the current file. I am considering removing the ability to statically link files, in part because it could lead to duplication of object code and other problems.

A file can be dynamically linked by using the '\#using' directive followed by the name of the file to link. This tells the interpreter to load the file when the current file is loaded. The file must already exist so that the reifier can verify that the types and/or functions it contains are used correctly.

## Partial Files
...