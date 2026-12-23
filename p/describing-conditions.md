
# Describing conditions

## Table of contents

- [Overview](#overview)
- [The condition field](#the-condition-field)
- [Variable state in conditions](#variable-state-in-conditions)
- [Supported condition forms](#supported-condition-forms)
  - [Boolean variable reference](#boolean-variable-reference)
  - [Boolean equality comparison](#boolean-equality-comparison)
  - [Integer comparison](#integer-comparison)
  - [SpringEL ternary expression](#springel-ternary-expression)
- [How conditions affect execution](#how-conditions-affect-execution)
- [Requirements](#requirements)
- [Complete example](#complete-example)
- [An optional step](#an-optional-step)

- [to Index](Home)
- [to SourceCode](source-code)
- [to Internal functions](internal-function)


## Overview

Conditions allow processes in a SourceCode to be executed or skipped based on the runtime 
value of a variable. When a process has a `condition` field, the Dispatcher evaluates the 
condition before executing the process. If the condition evaluates to `true`, the process 
runs normally. If it evaluates to `false`, the process and all its sub-processes are marked 
as `SKIPPED`.

Conditions are evaluated using Spring Expression Language (SpEL) with a custom evaluation 
context (`MhEvalContext`) that resolves variable names to their stored values in the database.


## The condition field

The `condition` field is specified on a process definition in SourceCode YAML:

```yaml
processes:
  - code: my-conditional-process
    name: my-conditional-process
    condition: hasObjectives
    function:
      code: mh.nop
      context: internal
    subProcesses:
      logic: sequential
      processes:
        - code: do-work
          name: do-work
          function:
            code: some-function:1.0
```

In this example, the entire `my-conditional-process` (including its subProcesses) will only 
execute if the variable `hasObjectives` contains the string value `"true"`.


## Variable state in conditions

Condition variables are regular MH Variables. They hold string values that are interpreted 
as Boolean or Integer depending on the condition form used.

A variable used in a condition must be:
- Declared and initialized by an upstream process (e.g. via `mh.evaluation` or as an output 
  of an internal/external function)
- Accessible in the current task context (visible by variable scoping rules)

Typical variable values for boolean conditions are the strings `"true"` or `"false"`, 
stored via `mh.evaluation` or written by an internal function.

For integer conditions, the variable must contain a string that parses to an integer 
(e.g. `"0"`, `"5"`, `"42"`).


## Supported condition forms

### Boolean variable reference

The simplest form — just the variable name. The variable's string content is parsed as boolean.

```yaml
condition: hasObjectives
```

The variable `hasObjectives` is read from the database. If its content is `"true"` 
(case-insensitive), the condition passes. Any other value (including `"false"`, `"0"`, 
empty string) evaluates to `false`.

Internally, SpEL resolves the variable name via `PropertyAccessor.read()` which returns a 
`VariableHolder`. The `TypeConverter` then converts `VariableHolder → Boolean` by reading 
the variable content as a string and calling `Boolean.parseBoolean()`.


### Boolean equality comparison

Explicit comparison of a variable against a boolean literal:

```yaml
condition: hasObjectives==true
```

```yaml
condition: hasObjectives==false
```

SpEL uses the `TypeComparator` to compare the left operand (`VariableHolder`) against the 
right operand (`Boolean` literal). The comparator detects that this is a boolean comparison, 
extracts the string value from the variable, parses it as boolean, and compares.


### Integer comparison

Variables containing integer values can be compared:

```yaml
condition: counter==0
```

```yaml
condition: 'counter > 5'
```

The `TypeComparator` falls back to integer comparison when neither operand is boolean. 
The variable's string content is parsed via `Integer.valueOf()`. If the content is not a 
valid integer, an `EvaluationException` is thrown.

Note: expressions containing `>`, `<`, or spaces must be quoted in YAML to avoid parsing issues.


### SpringEL ternary expression

The most explicit form, using SpEL's ternary operator:

```yaml
condition: 'hasObjectives ? true : false'
```

```yaml
condition: '!hasObjectives ? true : false'
```

The ternary operator triggers SpEL's `TypeConverter.convertValue()` which handles 
`VariableHolder → Boolean` conversion. This form was the only working pattern before the 
TypeConverter and TypeComparator were fixed to support the simpler forms above.

While functional, the simpler forms (`condition: varName` or `condition: varName==true`) 
are preferred for readability. The ternary form is useful when negation or more complex 
logic is needed.


## How conditions affect execution

When a condition evaluates to `false`:

1. The Dispatcher calls `skipTask()` on the conditional process's task
2. The task state is set to `SKIPPED`
3. All child tasks within the process's subProcesses are also set to `SKIPPED` via 
   cascade propagation through the execution context graph
4. Sibling processes (processes at the same level that are not children of the skipped 
   process) continue to execute normally — `SKIPPED` is flow control, not an error

This means `SKIPPED` behaves differently from `ERROR`:
- `ERROR` on a parent blocks its siblings from advancing to `INIT`
- `SKIPPED` on a parent does **not** block siblings — they proceed as normal


## Requirements

1. The SourceCode **must** have `strictNaming: true` at the source level. This is required 
   because condition evaluation relies on the same SpEL engine used by `mh.evaluation`, 
   which requires strict naming for unambiguous variable resolution.

```yaml
version: 5
source:
  strictNaming: true
  uid: my-source-code-1.0
```

2. The condition variable must be initialized before the conditional process executes. 
   Typically this is done via `mh.evaluation` in an earlier process:

```yaml
- code: mh.set-flag
  name: set flag
  function:
    code: mh.evaluation
    context: internal
  outputs:
    - name: hasObjectives
      nullable: true
  metas:
    - expression: hasObjectives = 'true'
```

Or by an internal function that writes a boolean string to an output variable.


## Complete example

This example shows a SourceCode where an objective processing block only runs if 
a preceding function determined that objectives exist:

```yaml
version: 5
source:
  strictNaming: true
  uid: conditional-example-1.0
  processes:
    - code: mh.check-state
      name: check state
      function:
        code: my-check-function:1.0
      outputs:
        - name: hasWork
          nullable: true

    - code: mh.conditional-block
      name: conditional work
      condition: hasWork
      function:
        code: mh.nop
        context: internal
      subProcesses:
        logic: sequential
        processes:
          - code: do-work
            name: do actual work
            function:
              code: my-work-function:1.0
            inputs:
              - name: hasWork
            outputs:
              - name: workResult

    - code: mh.finish
      name: finish
      function:
        code: mh.finish
        context: internal
```

In this example:
- `my-check-function:1.0` runs first and writes `"true"` or `"false"` to the `hasWork` variable
- If `hasWork` is `"true"`, the `mh.nop` block and its subProcesses execute normally
- If `hasWork` is `"false"`, the entire conditional block (including `do-work`) is SKIPPED
- `mh.finish` always runs regardless of the condition outcome

## An optional step

A task skipped by its own condition takes the tasks after it in the same sequence with it. A step that may be skipped while 
the steps after it must still run is therefore written as two nested `mh.nop` processes: a plain one, the wrapper, and inside 
it one with the condition, the gate. The work is the gate's subProcess. In the DSL:

````
author-wrapper := internal mh.nop {
    sequential {
        author-gate := internal mh.nop {
            when testAuthor ? true : false
            <- testAuthor
            sequential {
                author := my-author-function:1.0 {
                    -> authorResult: ext=".txt"
                }
            }
        }
    }
}

verify := my-verify-function:1.0 { ... }
````

- If `testAuthor` is `"true"`, `author` runs and `verify` runs after it
- If `testAuthor` is `"false"`, the gate and `author` are SKIPPED; the wrapper isn't, so `verify` runs
- Two gates with opposite conditions, each in a wrapper, make an if / else
