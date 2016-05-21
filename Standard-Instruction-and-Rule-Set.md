## Categories
1. [Single-value Instructions](#single-value-instructions)
   * [ADD](#add)
   * [SUB](#sub)
   * [INC](#inc)
   * [DEC](#dec)
   * [NEG](#neg)
   * [MOV](#mov)
   
1. [Multi-value Instructions](#multi-value-instructions)
   * [MADD](#madd)
   * [MSUB](#msub)
   * [MINC](#minc)
   * [MDEC](#mdec)
   * [MNEG](#mneg)

1. [Register-as-Storage Instructions](#register-as-storage-instructions)
   * [PUSH](#push)
   * [POP](#Pop)
   * [CLRSTACK](#clrstack)
   * [Q](#q)
   * [DEQ](#deq)
   * [CLRQ](#clrq)
   * [GET](#get)
   * [SET](#set)

1. [Jumps](#jumps)
   * [JMP](#jmp)
   * [JRO](#jro)
   * [JEZ](#jez)
   * [JNZ](#jnz)
   * [JLZ](#jlz)
   * [JGZ](#jgz)

1. [Miscellaneous Instructions](#miscellaneous-instructions)
   * [NOP](#nop)

1. Rules 

## Notation
When discussing overloads the first word is always the opcode. The operands are specified in an `X:Y` form where X is a name for the operand to make it easier to describe the overloads behaviour and `Y` is the type of the operand. The possible types are the following:
* `NUMBER` - an integer number
* `REGISTER` - a single-value or multi-value register
* `READ_PORT` - a readable Communication Port
* `WRITE_PORT` - a writeable Communication Port
* `LABEL` - a label

Implicit parameters are enclosed by `<` and `>` characters. Implicit parameters are automatically passed to the instructions. Mostly implicit parameters are registers. If the demanded implicit parameter cannot be passed to the instruction (for example when there's an attempt to use `PUSH` on a node without a `STACK` register) then the source code will not be executed.

## Single-value Instructions
### ADD 
Performs an addition on its operands.
#### Source code
[Add.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Add.groovy)
#### Overloads
* `ADD X:NUMBER R:REGISTER`

   Adds `X` to the value found in the first slot of `R`.
* `ADD R1:REGISTER R2:REGISTER`

  Adds the value stored in the first slot of `R1` to the value stored in the first slot of `R2`.

----

### SUB
Performs a subtraction on its operands.
#### Source code
[Sub.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Sub.groovy)
#### Overloads
* `SUB X:NUMBER R:REGISTER`
   
   Subtracts `X` from the value stored in the first slot of `R`.

* `SUB R1:REGISTER R2:REGISTER`
   
   Subtracts the value stored in the first slot of `R1` from the value stored in the first slot of `R2`.

----

### INC
Increases its operand by one.
#### Source code
[Inc.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Inc.groovy)
#### Overloads
* `INC R:REGISTER`
   
   Increases the value stored in the first slot of `R` by one. The same as `ADD 1 R`.

----

### DEC
Decreases its operand by one.
#### Source code
[Dec.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Dec.groovy)
#### Overloads
* `DEC R:REGISTER`
   
   Decreases the value stored in the first slot of `R` by one. The same as `SUB 1 R`.

----

### NEG
Performs a negation on its operand.
#### Source code
[Neg.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Neg.groovy)
#### Overloads
* `NEG R:REGISTER`
   
   Negates the value stored in the first slot of `R`.

----

### MOV
Moves values between registers or ports.
#### Source code
[Mov.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Mov.groovy)
#### Overloads
* `MOV R:REGISTER WP:WRITE_PORT`
   
   Writes the value stored in the first slot of `R` to `WP`. Blocks until `WP` gets read.

* `MOV RP:READ_PORT R:REGISTER`
   
  Reads the value from `RP` into the first slot of `R`. `RP` will be empty after the read operation executes. Blocks until data is available on `RP`.

* `MOV X:NUMBER R:REGISTER`

  Stores `X` in the first slot of `R`.


* `MOV X:NUMBER WP:WRITE_PORT`

   Writes `X` to `WP`.

## Multi-value Instructions
### MADD 
Performs an addition on its operands. Supports multi-value registers.
#### Source code
[Madd.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Madd.groovy)
#### Overloads
* `MADD X:NUMBER R:REGISTER`

   Adds `X` to the value of `R`'s each slot.
* `MADD R1:REGISTER R2:REGISTER`

   Adds the value stored in the first slot of `R1` to the value of `R2`'s each slot.

----

### MSUB
Performs a subtraction on its operands. Supports multi-value registers.
#### Source code
[Msub.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Msub.groovy)
#### Overloads
* `SUB X:NUMBER R:REGISTER`
   
   Subtracts `X` from the value of `R`'s each slot.

* `SUB R1:REGISTER R2:REGISTER`
   
   Subtracts the value stored in the first slot of `R1` from the value of `R2`'s each slot.

----

### MINC
Increases its operand by one. Supports multi-value registers.
#### Source code
[Minc.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Minc.groovy)
#### Overloads
* `MINC R:REGISTER`
   
   Increases the value stored in each slot of `R` by one. The same as `MADD 1 R`.

----

### MDEC
Decreases its operand by one. Supports multi-value registers.
#### Source code
[Mdec.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Mdec.groovy)
#### Overloads
* `MDEC R:REGISTER`
   
   Decreases the value stored in each slot of `R` by one. The same as `MSUB 1 R`.

----

### MNEG
Performs a negation on its operand. Supports multi-value registers.
#### Source code
[Mneg.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Mneg.groovy)
#### Overloads
* `MNEG R:REGISTER`
   
   Negates the value stored in each slot of `R`.


## Register-as-Storage Instructions
### PUSH
Pushes a number to the top of the stack. If the stack is full does nothing.
#### Source code
[Push.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Push.groovy)
#### Overloads
* `PUSH <ACC> <STACK> <STACKPTR>`
   
   Pushes the value stored in the first slot of the `ACC` register to the top of the `STACK` register and increases the value of the `STACKPTR` register by one.

----

### POP
Pops a number off from the top of the stack. If the stack is empty does nothing.
#### Source code
[Pop.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Pop.groovy)
#### Overloads
* `POP <ACC> <STACK> <STACKPTR>`
   
   Pops the number on the top of the `STACK` register into the first slot of the `ACC` register and decreases the value of the `STACKPTR` register by one. Overwrites the previous value of `ACC`.

----

### CLRSTACK
Clears the stack.
#### Source code
[ClrStack.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/ClrStack.groovy)
#### Overloads
* `CLRSTACK <STACKPTR>`
   
   Indirectly clears the stack by setting the value of the `STACKPTR` to zero.

----

### Q 
Puts a number to the back of the queue. If the queue is full does nothing.
#### Source code
[Q.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Q.groovy)
#### Overloads
* `Q <ACC> <QUEUE> <QPTR>`
   
   Pushes the value stored in the first slot of the `ACC` register to the back of the queue maintained in the `QUEUE` register and increases the value of the `QPTR` register by one.

----

### DEQ 
Removes a number from the front of the queue. If the queue is empty does nothing.
#### Source code
[Deq.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Deq.groovy)
#### Overloads
* `DEQ <ACC> <QUEUE> <QPTR>`
   
   Removes the number from the front of the `QUEUE` register and stores it in the first slot of the `ACC` register then decreases the value of the `QPTR` register by one. Overwrites the previous value of `ACC`.

----

### CLRQ
Clears the queue.
#### Source code
[ClrQ.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/ClrQ.groovy)
#### Overloads
* `CLRQ <QPTR>`
   
   Indirectly clears the queue by setting the value of the `QPTR` to zero.

----

### GET
Gets a number from a register.
#### Source code
[Get.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Get.groovy)
#### Overloads
* `GET R:REGISTER X:NUMBER <ACC>`
   
   Gets the value from the `X`th slot of `R`and puts it into the first slot of the `ACC` register. Overwrites the previous value of `ACC`. If `X` is greater than the capacity of `R` then does nothing.


----

### SET
Sets the value stored in a register.
#### Source code
[Set.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Set.groovy)
#### Overloads
* `SET R:REGISTER X:NUMBER Y:NUMBER`
   
   Sets the value of the `X`th slot of `R` to `Y`. If `X` is greater than the capacity of `R` then does nothing.

* `SET R1:REGISTER X:NUMBER R2:REGISTER`
   
   Sets the value of the `X`th slot of `R1` to the value stored in the first slot of `R2`. If `X` is greater than the capacity of `R1` then does nothing.

## Jumps
### JMP
Performs an unconditional jump.
#### Source code
[Jmp.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jmp.groovy)
#### Overloads
* `JMP L:LABEL`

    Performs an unconditional jump to the code position marked by `L`.

----

### JRO
Performs an unconditional relative offset jump.
#### Source code
[Jro.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jro.groovy)
#### Overloads
* `JRO X:NUMBER`

   Performs a jump to a relative offset specified as the value of `X`. `JRO -1` jumps to the previous instruction, `JRO 1` jumps to the next instruction and `JRO 0` means an infinite "loop".

----

### JEZ
Performs a jump if the value stored in the first slot of the `ACC` register is equal to *zero*.
#### Source code
[Jez.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jez.groovy)
#### Overloads
* `JEZ L:LABEL <ACC>`

   Jumps to the code position marked by `L` if the specified condition holds.

----

### JNZ
Performs a jump if the value stored in the first slot of the `ACC` register is **not** equal to *zero*.
#### Source code
[Jnz.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jnz.groovy)
#### Overloads
* `JNZ L:LABEL <ACC>`

   Jumps to the code position marked by `L` if the specified condition holds.


----

### JLZ
Performs a jump if the value stored in the first slot of the `ACC` register is less than *zero*.
#### Source code
[Jlz.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jlz.groovy)
#### Overloads
* `JLZ L:LABEL <ACC>`

   Jumps to the code position marked by `L` if the specified condition holds.


----

### JGZ
Performs a jump if the value stored in the first slot of the `ACC` register is greater than *zero*.
#### Source code
[Jgz.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Jgz.groovy)
#### Overloads
* `JGZ L:LABEL <ACC>`

   Jumps to the code position marked by `L` if the specified condition holds.

## Miscellaneous Instructions
### NOP
Does nothing. Consumes one cycle.
#### Source code
[Nop.groovy](../blob/master/cd2t-100-sirs/src/main/resources/groovy/Nop.groovy)
#### Overloads
* `NOP`