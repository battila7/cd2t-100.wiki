CD2T-100 is a processor architecture emulator inspired by TIS-100. The emulator consists of an arbitrary number of processor nodes (computation units) that execute instructions in a parallel manner. 

## The Architecture
### Execution Model
The parallel execution is actually a serial execution model that looks like real parallel execution from the user's point of view. Each time the emulator receives a clock signal communication ports between the nodes are stepped. After the ports have been stepped it's time for a node execution cycle. Starting from the first node, each node is stepped only one at a time. After the last node's just completed its cycle the emulator publishes the execution data (port, register and instruction pointer values). 

Because clock signal frequency is relatively low and each node executes only one instruction in a clock cycle we can safely use serial execution model. However the actual execution time scales linearly with the number of nodes, so we must be careful when adjusting the number of nodes (and ports) and the frequency.

It should be noted though that real parallelism could be achieved since there are no dependencies between node instructions when in the execution phase. One should not forget the fact that instructions are not atomic and take different time to execute. This makes proper synchronization extremely important when thinking about parallelism.

### Computation Units (Nodes)
Computation Units are the main building blocks of the emulator. They do the real work by executing the instructions. In an emulator, all nodes share the same instruction set and preprocessor rule list but they may differ in their register set. Nodes may also have different source code capacities (counted in lines not instructions).

Every Computation Unit has an `ACC` and a `BAK` register to ensure compatibility with the TIS-100 programs and offer common registers implicit instruction parameters.

Registers are made up of *slots* (at least one). That way we can talk about *single-value* and *multi-value* registers. Most instructions operate on the first slot of the registers but there are SIMD-like instructions that perform the same operation on all slots of a specified multi-value register.

### Communication Ports (CPs)
Multiple nodes make no sense without a data sharing facility between them. That's what Communication Ports are designed for. They are like single-value registers between Computation Units providing a writeable end for the *from* node and a readable end for the *to* node. In contrast to the registers CPs does not store a default value. CPs are empty by default and after being read.

### Instruction Timings
By default all instructions execute in one cycle. However an instruction is only executed if all of it's read dependencies are fulfilled. In other words, a node only execute its current instruction if all the data needed by the instruction is present. The same applies for write operation. Execution only proceeds to the next instruction if the node's all CPs are empty. 

## Features
### Standard Instruction and Rule Set
The original TIS-100 instructions and some (actually tons of) new ones form the Standard Instruction and Rule Set (SIRS) along with some preprocessor rules. The SIRS includes instructions for multi-value register operations together with their single-value counterparts. The aim of the SIRS is to provide a general-purpose reference instruction set for the Computation Units.

This set includes special instructions too that are tightly coupled with appropriate registers. One example is the `PUSH` instruction which requires the presence of a single-value `STACKPTR` and a multi-value `STACK` register.

You can find detailed information about the SIRS at here.

### Custom Instructions
CD2T-100 does not have a fixed instruction set, even instructions in the SIRS can be replaced or modified. Custom instructions can be freely implemented in Groovy and have a great control over a processor node. 

For more information about custom instructions, see the Custom Instruction Guidelines page.

### Preprocessor Rules
The behaviour of instructions can be modified runtime with preprocessor rules. These are emulator-global (not node-local) variables making custom instructions even more powerful.

It's worth mentioning that rules cannot be added to CD2T-100. They must be declared as required by the instructions. 

Please check out the SIRS for more information about rules used by the standard instructions.