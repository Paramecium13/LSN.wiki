LSN allows programmers to write *conversations*, which can be used to create more complex player-NPC dialog than can be created with simple choice structures.

**WIP**
**To see the syntax, look at the conversation in *Test\src\Main.lsn* **

# Conversations
A conversation consists of *nodes*, which represent a point where the player is presented with a list of options to select from. Nodes contain *branches*, which represent the aforementioned options.

To run a conversation, just call it like you would a function (or a method, if it's defined inside a script class). It can even have parameters!
## Conversation Start Block
The conversation's start block is run when the conversation starts.
## Variable Declarations

## Nodes
The node whose declaration starts with *auto* (I'll probably change that to *start* later) is the first node to run when the conversation starts. If no node is marked with *auto*, the one listed first runs first.


### Start Block
A node's start block runs when the node is entered...
### Branches

#### Prompt
A branch's prompt is the text that is displayed to the player for that branch.
#### Condition
A condition is a boolean expression that determines whether or not the branch will be displayed to the player.
#### Action
The branch's action is the code that runs if the player selects that branch. It can contain any code you could put in the body of a function. To go to a different node, actions can contain a *set node* statement. If the action does not contain a *set node* statement or if no *set node* statement was executed, then the conversation will return to the branch's containing node at the end of the action.

In the action, a return statement causes the code to return to the current node. Note that the current node is not necessarily the node containing the branch; a previous *set node* statement in the action may have changed the current node.

The *end conversation* statement is used to end the conversation. Without it, the conversation will last forever!