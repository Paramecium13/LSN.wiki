...


# Linking
Linking is used to access types and functions defined in another file. LSN files are linked dynamically at load time. 

A file can be dynamically linked by using the '\#using' directive followed by the name of the file to link. This tells the interpreter to load the file when the current file is loaded. The file must already exist so that the reifier can verify that the types and/or functions it contains are used correctly.

## Partial Files
    throw new NotImplementedException()