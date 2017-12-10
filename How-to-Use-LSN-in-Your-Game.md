...

The game needs to implement three different interfaces to use LSN.

# _IInterpreter_
This interface defines the LSN Interpreter, which is used to execute LSN code.  Many of the methods it defines are used to run general purpose LSN code that does not directly interact with the game. For example, using variables and calling functions. These functions are implemented by the Interpreter abstract class. Users are strongly recommended to implement _IInterpreter_ by extending _Interpreter_ and implementing its abstract methods.

The abstract methods of _Interpreter_ that need to be implemented are used to execute game specific functionality in certain LSN statements and/or control structures. For most of these methods, you are free to use their parameters as you want so as to make the corresponding LSN code behave how you want for your game. For example, in the _GiveItem_ and _GiveGold_ methods, you may assume that the target parameter is an instance of a specific host interface that wraps a specific type of object in your game, such as a character or a container. Or you may decide that is is a string or integer that uniquely identifies an inventory. Or you could allow it to be either one and handle it accordingly.
These are the abstract methods of Interpreter that need to be implemented:
* _void GiveItemTo(LsnValue id, int amount, LsnValue target)_: This method is called by the _give item_ statement in LSN. The id parameter is meant to be the id of the item to give (or take). It may be an integer, a string, or whatever; LSNr does not restrict its type. The amount parameter is, obviously, the amount of the item to give. If it is negative, the assumption is that that amount will be removed from the target. The LSN source code may choose not to specify an amount, which means that only one item is being given and LSNr provides the value of 1. The target parameter represent the character or container that will receive (or lose) the item(s). The LSN source code may not specify a target, in which case LSNr provides the value of nil. When the value is nil, the assumption is that it applies to the player character. But, as mentioned above, you are free to interpret the parameters to mean whatever you want them to and act accordingly. 
* _void GiveGoldTo(int amount, LsnValue target)_: This method is called by the _give gold_ statement in LSN. It is essentially the same as _give item_, except that the item being given is gold (or whatever currency your game's world uses).
* _void Say(string message, LsnValue graphic, string title)_:
* _int DisplayChoices()_:

Interpreter.Run(Statement[] code, string resourceFilePath, int stackSize, LsnValue[] parameters)
is the entry point for executing LSN code...


# _IResourceManager_


# _IHostInterface_
