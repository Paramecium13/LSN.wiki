The script object--host interface system is the key abstraction provided by LSN. It allows code in the game engine to cause LSN code to execute and LSN code to execute specified code in the game engine.

## Host
Script objects can have a host, which is a host interface (its type is a host interface type). The script object's host can be referenced in its methods and event listeners through the 'host' keyword. This can be done to pass it to functions or methods or call its methods. Bad things will happen if a script object without a host tries to do this.

## Properties
Properties have a type and a value. They are assigned values when the script object is created and cannot be modified.

## Fields
Fields also have a type and a value. They can be given values when the script object is created and can be modified.

## Methods
Methods can be marked as 'abstract' or 'virtual' ... ... ...

## Event Listeners


## States

