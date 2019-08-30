_Note: Both this article and what it describes are works in progress and subject to frequent changes and corrections_

This article is the specification for the LSN Virtual Machine and describes the expected behavior. Though it occasionally mentions details of the .NET implementation, it is intended to be used as a reference for creating LSN Virtual Machines in other languages.

The LSN Virtual Machine is a stack machine; its instructions operate on data stored in an _Evaluation Stack_.

# Memory Model

The data values that LSN works with are stored in 16-byte (assuming an underlying 64-bit architecture) values called **LSN Values**, which consist of an 8-byte double precision floating point number, which can also be used to represent a 32-bit integer by simple casting, and an 8-byte reference, which can refer to any kind of LSN object. This strange and likely inefficient structure came into use with the old object based interpretation in which all implementations of the Evaluate(...) method needed to have the same return type. The 8-byte floating point value was added to avoid having to unbox/box int and double values at the start/end of each Evaluate(...) method. This structure is being retained in the virtual machine to ease the transition away from the previous mode of interpretation. Future versions of the VM will not use the LSN Value structure.

## Registers

Yes, the LSN VM is a stack machine, but it still has a few special-purpose registers. Their contents are not directly accessed by instructions and are stored not as LSN Values, but as data types of the host language/runtime (e.g. integers and references).

_List of Registers_
* **Next Instruction:** The index of the next instruction to execute
* **Target:** The index of the _target instruction_. For more information, see something in the Instructions section of this page.
* **Current Procedure:** Information about the current procedure, namely a reference to the file containing it, its offset within the file's instruction segment, and the size of its stack frame.

## Evaluation Stack

The virtual machine stores intermediate results of expression evaluation, non-virtual procedure arguments, and procedure return values on the evaluation stack. Instructions pop their input value(s) from the stack and push their result onto it. For example, a binary arithmetic instruction, such as add or multiply, will pop its two inputs from the stack, perform its operation, and push the result onto the stack.

## Call-Return Stack

This is analogous to the stack 