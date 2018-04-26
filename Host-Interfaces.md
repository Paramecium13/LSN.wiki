Host interfaces are bridges between the game engine and LSN. Each instance of a host interface wraps an object in the game engine; methods called on the host interface instance in LSN are passed along to the object in the game engine. Additionally, the object in the game engine (or some other part of the game engine) can send information to LSN by a host interface's event (the implementation of this is left to the game engine). Because host interfaces are tightly coupled to parts of the game engine, the LSN host interface definitions should only be created and modified by or in tandem with the people who develop the corresponding part(s) of the game engine.
While LSN host interface definitions must be created and modified with caution, the definitions and accompanying documentation should be readily visible to scripters so they can write code that correctly interacts with the game engine.

## Method Definitions


## Event Definitions
