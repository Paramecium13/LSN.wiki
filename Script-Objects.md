The script object--host interface system is the key abstraction provided by LSN. It allows code in the game engine to cause LSN code to execute and LSN code to execute specified code in the game engine. 

A script object can be marked as _unique_, meaning that there can only ever be one instance of it in the game. This instance is typically created when a new game is started (or, the first time it is requested in a new game) and is saved into and loaded from the save file. The instance of a unique script object can be referenced in any piece of code by using its type name. Unique script objects are very useful for implementing something there is only one of in a game, such as a specific quest.

## Host
Script objects can have a host, which is a host interface (its type is a host interface type). The script object's host can be referenced in its methods and event listeners through the 'host' keyword. This can be done to pass it to functions or methods or call its methods. Bad things will happen if a script object without a host tries to do this.

## Properties
Properties have a type and a value. They are assigned values when the script object is created and cannot be modified.

## Fields
Fields also have a type and a value. They can be given values when the script object is created and can be modified.

## Methods
Methods are like functions but 'belong' to an object. For a piece of code to call a method of a script object, that code needs a reference to a script object of that type.
Methods can be marked as 'abstract' or 'virtual'. An abstract method is not implemented in the main body of the script object but it must be implemented by each one of the script object's states. A virtual method is implemented in script object's main body but its states can optionally override it.

## Event Listeners


## States

