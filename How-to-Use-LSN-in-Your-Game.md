...
# Interfaces
In order for a game to run LSN scripts, it needs to implement three different interfaces to use LSN.

## _IInterpreter_
This interface defines the LSN Interpreter, which is used to execute LSN code.  Many of the methods it defines are used to run general purpose LSN code that does not directly interact with the game. For example, using variables and calling functions. These functions are implemented by the Interpreter abstract class. Users are strongly recommended to implement _IInterpreter_ by extending _Interpreter_ and implementing its abstract methods.

The abstract methods of _Interpreter_ that need to be implemented are used to execute game specific functionality in certain LSN statements and/or control structures. For most of these methods, you are free to use their parameters as you want so as to make the corresponding LSN code behave how you want for your game. For example, in the _GiveItem_ and _GiveGold_ methods, you may assume that the target parameter is an instance of a specific host interface that wraps a specific type of object in your game, such as a character or a container. Or you may decide that is is a string or integer that uniquely identifies an inventory. Or you could allow it to be either one and handle it accordingly.
These are the abstract methods of Interpreter that need to be implemented:
* **_void GiveItemTo(LsnValue id, int amount, LsnValue target)_**: This method is called by the _give item_ statement in LSN. The _id_ parameter is meant to be the unique id of the item to give (or take). It may be an integer, a string, or whatever; LSNr does not restrict its type. The _amount_ parameter is, obviously, the amount of the item to give. If it is negative, the assumption is that that amount will be removed from the target. The LSN source code may choose not to specify an amount, which means that only one item is being given and LSNr provides the value of 1. The _target_ parameter represent the character or container that will receive (or lose) the item(s). The LSN source code may not specify a target, in which case LSNr provides the value of nil. When the value is nil, the assumption is that it applies to the player character. But, as mentioned above, you are free to interpret the parameters to mean whatever you want them to and act accordingly. 
* **_void GiveGoldTo(int amount, LsnValue target)_**: This method is called by the _give gold_ statement in LSN. It is essentially the same as _give item_, except that the item being given is gold (or whatever currency your game's world uses).
* **_void Say(string message, LsnValue graphic, string title)_**: This method is called by the _say_ statement in LSN. It is intended to be used to display a message on screen to the player. The _message_ parameter is the text to be displayed on screen. If you want to use some sort of text formatting in your messages, such as different colors, feel free to do so. The _graphic_ parameter is meant to be some sort of identifier for a graphic to be displayed with the message. Unless the LSN source code specifies a value for it, its value is nil. Feel free to interpret it however you want. The _title_ parameter is meant to be a title of sorts for the message, perhaps the name of the speaker. Unless the LSN source code specifies a value for it, it has a value of null. Feel free to interpret it however you want. It is strongly recommended that this method does not return until the player has dismissed the message or it has otherwise closed.
* **_int DisplayChoices()_**: This method is called by the choice control structure. It should display a series of choices to the player and return the integer associated with that choice. The choices and their associated integers are stored in the property _Choices_ of type _IReadOnlyList<Tuple<string, int>>_. The order of the choices in this list is intended to be their order in however they are displayed. It is critical that this method return the exact integer that corresponds with the choice the player selects and that it not return until the player makes a choice.

Interpreter.Run(Statement[] code, string resourceFilePath, int stackSize, LsnValue[] parameters)
is the entry point for executing LSN code...


## _IResourceManager_
This interface is used to interact with the file system(s) the game uses to store binary LSN resource files and saved data.
As with _IInterpreter_, LSN provides a partially implemented version of _IResourceManager_, named _ResourceManager_. It has four abstract methods that need to be implemented.
* **_ScriptObject GetUniqueScriptObject(string name)_**: This method loads the instance of a unique script object from the saved game. Perhapse the method should also have a parameter for the path of the script file where the unique script object is defined; I think I've gone back and forth on this.
* **_LsnResourceThing GetResourceFromFile(string path)_**: This method loads a binary LSN file from wherever the game stores it. Implementations of this method should use the LsnResourceThing.Read(...) method to load the resource.
* **_LsnValue[] LoadValues(string id)_**: This method and the following method are part of a feature that is not fully implemented. When it is fully implemented, it will allow LSN functions to load and save some or all of their variables in the game's save file.
* **_SaveValues(LsnValue[] values, string id)_**: See above.


## _IHostInterface_


Thr partial implementation of this is incomplete and should not be used in its current state.

IHostInterface has three methods that need to be implemented:
* **_LsnValue CallMethod(string name, LsnValue[] arguments)_**: This method calls a host interface method, which is implemented in the game's code... It returns the value that the host interface method returms; if it does not have a return type, it should return LsnValue.Nil.
* **_void SubscribeToEvent(string eventName, ScriptObject eventListener)_**: This method is used to subscribe the provided script object to this host interface's event with the given name.
* **_void UnsubscribeToEvent(string eventName, ScriptObject eventListener)_**: This method is used to unsubscribe the provided script object from this host interface's event with the given name.


Additionally, it needs to provide a way for the game to raise an event.

# Running LSN Code

