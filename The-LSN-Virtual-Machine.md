_Note: Both this page and what it describes are works in progress and subject to frequent changes and corrections_

The LSN Virtual Machine is a stack machine; its instructions operate on data stored in an _Evaluation Stack_.

# Memory Model



## Registers

Yes, the LSN VM is a stack machine, but it still has a few special-purpose registers. Their contents are not directly accessed by instructions and are stored not as LSN Values, but as data types of the host language/runtime (e.g. integers and references).

_List of Registers_
* **Next Instruction:** The index of the next instruction to execute
* **Target:** The index of the _target instruction_. For more information, see something in the Instructions section of this page.
* **Current Procedure:** Information about the current procedure, namely a reference to the file containing it, its offset within the file's instruction segment, and the size of its stack frame.