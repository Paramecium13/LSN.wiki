...

The game needs to implement three different interfaces to use LSN.

# _IInterpreter_
This interface defines the LSN Interpreter, which is used to execute LSN code.  Many of the methods it defines are used to run general purpose LSN code that does not directly interact with the game. For example, using variables and calling functions. These functions are implemented by the Interpreter abstract class. Users are strongly recommended to implement _IInterpreter_ by extending _Interpreter_ and implementing its abstract methods.

These are the abstract methods of Interpreter that need to be implemented:
* _void GiveItemTo(LsnValue id, int amount, LsnValue target)_:
* _void GiveGoldTo(int amount, LsnValue target)_:
* _void Say(string message, LsnValue graphic, string title)_:
* _int DisplayChoices()_:

Interpreter.Run(Statement[] code, string resourceFilePath, int stackSize, LsnValue[] parameters)
is the entry point for executing LSN code...


# _IResourceManager_


# _IHostInterface_
