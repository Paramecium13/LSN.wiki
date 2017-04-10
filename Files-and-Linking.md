...


# Linking
Linking is used to access types and functions defined in another file. LSN files can be linked statically, at reification time, or dynamically, at load time from within the game. 

A file can be statically linked by using the '\#include' directive, followed by the name of the file to link. This instructs the reifier to load the file and include all its functions and types in the current file.

A file can be dynamically linked by using the '\#using' directive followed by the name of the file to link. This tells the interpreter to load the file when the current file is loaded. Due to the current nature of the type system, any types from a dynamically linked file that are used will be included in the file.