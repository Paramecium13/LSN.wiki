_Note: Both this article and what it describes are works in progress and subject to frequent changes and corrections_

This article is the specification for the LSN Virtual Machine and describes the expected behavior. Though it occasionally mentions details of the .NET implementation, it is intended to be used as a reference for creating LSN Virtual Machines in other languages.

The LSN Virtual Machine is a stack machine; its instructions operate on data stored in an _Evaluation Stack_.

# Memory Model

The data values that LSN works with are stored in 16-byte (assuming an underlying 64-bit architecture) values called **LSN Values**, which consist of an 8-byte double precision floating point number, which can also be used to represent a 32-bit integer by simple casting, and an 8-byte reference, which can refer to any kind of LSN object. This strange and likely inefficient structure came into use with the old object based interpretation in which all implementations of the Evaluate(...) method needed to have the same return type. The 8-byte floating point value was added to avoid having to unbox/box int and double values at the start/end of each Evaluate(...) method. This structure is being retained in the virtual machine to ease the transition away from the previous mode of interpretation. Future versions of the VM will not use the LSN Value structure.

## Registers

Yes, the LSN VM is a stack machine, but it still has a few special-purpose registers. Their contents are not directly accessed by instructions and are stored not as LSN Values, but as data types of the host language/runtime (e.g. integers and references).

_List of Registers_
* **Next Instruction:** The index of the next instruction to execute
* **Target:** The index of the _target instruction_. For more information, see the descriptions of the Jump to Target and Set Target instructions in the Instructions section of this article.
* **Current Procedure:** Information about the current procedure, namely a reference to the file containing it, its offset within the file's instruction segment, and the size of its stack frame.

## Evaluation Stack

The virtual machine stores intermediate results of expression evaluation, non-virtual procedure arguments, and procedure return values on the evaluation stack. Instructions pop their input value(s) from the stack and push their result onto it. For example, a binary arithmetic instruction, such as add or multiply, will pop its two inputs from the stack, perform its operation, and push the result onto the stack.

LSN Byte Code contains instructions for manipulating values on the stack. For details, see the relevant portion of the Instructions section.

## Call-Return Stack

This is analogous to the call-return stack in languages such as C/C++, C#, and Java. Despite its name, its contents will actually reside in the heap memory of the host application. The call-return stack stores local values of procedures and frequently their arguments as well. When a procedure is called, space for that procedures local values is allocated on the call-return stack. When it returns, that space is deallocated. To facilitate garbage collection done by the host language, deallocated space must be explicitly set to none, removing any object references that might prevent an unused object from being collected.

## The Heap

LSN does not really have a strong concept of the heap. ... Garbage collection is provided by the language/runtime...

# Instructions

16-bit operation code, 16-bits of data...

### Stack Manipulation

### Arithmetic and Logic

### Comparisons

### Flow Control

### Calling

### Constants

### Variables, Fields, and Elements

### Arrays and Lists

### Structs and Records

### Script Classes

### Miscellaneous LSN Operations

### Input

### Random Number Generation

### Debug

### Simple Math Functions