CD2T-100 is a processor architecture emulator with TIS-100-like features. The biggest deal about CD2T-100 is extensibility and flexibility. 

### Standard Instruction and Rule Set
The original TIS-100 instructions and a few exciting new ones form the Standard Instruction and Rule Set (SIRS) along with some preprocessor rules to make things even more fun!

You can find detailed information about the SIRS at here.

### Custom Instructions
CD2T-100 does not have a fixed instruction set, even instructions in the SIRS can be replaced or modified. Custom instructions can be freely implemented in Groovy and have a great control over a processor node. 

For more information about custom instructions, see the Custom Instruction Guidelines page.

### Preprocessor Rules
The behaviour of instructions can be modified runtime with preprocessor rules. These are emulator-global (not node-local) variables making custom instructions even more powerful.

It's worth mentioning that rules cannot be added to CD2T-100. They must be declared as required by the instructions. 

Please check out the SIRS for more information about rules used by the standard instructions.

### More Registers
A processor architecture with a number of nodes is a very funny thing to play with. But what if you can add more registers to the mix? Even registers with multiple values? Sounds pretty cool, huh?

A CD2T-100 processor node can have an arbitrary number of registers, but at least two (ACC, BAK). Registers can hold a single or multiple values. So, even though there are no Stack Memory Nodes stacks are available in CD2T-100 too!