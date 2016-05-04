## Introduction
On this page you can find the information needed to implement custom instructions in Groovy. Before writing your own instruction it's a good idea to examine instructions in the SIRS and get familiar with the architecture. This article assumes that the reader is familiar with Java and Groovy.

## Imports
You must not `import` any classes outside of the Java SE 8 API. Importing third-party classes will result in compilation failures and the instruction will not be registered.

The following classes should not be imported manually because they're automatically imported:
~~~
hu.progtech.cd2t100.formal.annotations.Opcode
hu.progtech.cd2t100.formal.annotations.Rules
hu.progtech.cd2t100.formal.annotations.Parameter
hu.progtech.cd2t100.formal.ParameterType
hu.progtech.cd2t100.formal.ReadResult
hu.progtech.cd2t100.computation.ExecutionEnvironment
org.apache.commons.lang3.mutable.MutableInt
~~~

## File Content Requirements
The Groovy file of the custom instruction can only contain one class. This class must be `public` and must not be `static`.

## Class Requirements
* The class in the Groovy file must be annotated with the `@Opcode` annotation. This annotation contains the opcode of the instruction. The value of the annotation must not be empty or `null` and must not contain any of the following characters:
~~~
'\t' '\r' '\n'  '!' ':' '@' '.' ' ' '#' ','
~~~
* The class must be annotated with the `@Rules` annotation containing an array of rule names required by the instruction. This array can be empty. The same rules apply for rule names as for the opcodes.

## Instruction Overloads
Each instruction overload is represented by an overloaded method called `apply`. The appropriate method will be selected and executed based on the formal parameter list. The return value will be discarded.

### Method Requirements
* `apply` methods must be `public`.
* `apply` methods must be `static`.
* `apply` methods must not throw checked exceptions.

### Parameter Requirements
The first formal parameter of an `apply` method must be of type `hu.progtech.cd2t100.computation.ExecutionEnvironment`. The preferred name for this parameter is `execEnv`.

The rest of the parameter list is the parameter list of the instruction overload. Each formal parameter must be annotated with the `@Parameter` annotation. This annotation contains the type and the implicit value of the parameter. The parameter type in the annotation must match the Groovy type of the parameter. The following pairs can be used:
~~~
ParameterType.NUMBER     -> int
ParameterType.READ_PORT  -> ReadResult
ParameterType.WRITE_PORT -> MutableInt
ParameterType.REGISTER   -> int[]
ParameterType.LABEL      -> String
~~~
Parameters with implicit values must come last. A parameter with an implicit value must not be proceeded by a parameter without implicit value. Use the `implicitValue` field of the `@Parameter` annotation to set an implicit value for a parameter.

## Examples
### NOP - Instruction skeleton
Actually `NOP` can be used as a skeleton for your custom instruction since its the minimal amount of code required for a functional instruction.
~~~ Groovy
@Opcode("NOP")
@Rules([])
class Nop {
  static void apply(ExecutionEnvironment execEnv) {
    /*
     *  Do nothing.
     */
  }
}
~~~

### DEC - Parameter annotation
Here you can see how the `@Parameter` annotation should be used.
~~~ Groovy
@Opcode("DEC")
@Rules([])
class Dec {
  static apply(ExecutionEnvironment execEnv,
               @Parameter(parameterType = ParameterType.REGISTER) int[] register) {
    --register[0];
  }
}
~~~

### JEZ - Implicit value
Inside the `@Parameter` annotation an implicit value can be specified for the parameter. This can be used to access an arbitrary register's value.
~~~ Groovy
@Opcode("JEZ")
@Rules([])
class Jez {
  static apply(ExecutionEnvironment execEnv,
               @Parameter(parameterType = ParameterType.LABEL) String label,
               @Parameter(parameterType = ParameterType.REGISTER,
                          implicitValue = "ACC") int[] accumulator) {
    if (accumulator[0] == 0) {
      execEnv.jumpToLabel(label);
    }
  }
}

~~~