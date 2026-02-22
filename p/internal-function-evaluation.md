
# Internal function mh.evaluation

## Table of contents

- [Definition](#definition)
- [strictNaming requirement](#strictnaming-requirement)
- [Metas](#metas)
- [Expression syntax](#expression-syntax)
- [Usage examples](#usage-examples)

- [to Index](Home)
- [to list of Internal functions](internal-function)

### Definition

`mh.evaluation` assigns values to output variables using simple expressions defined in the 
`expression` meta. It runs on the Dispatcher side and is used for setting constants, copying 
variable values, or initializing variables needed by downstream processes.


### strictNaming requirement

Any SourceCode that uses `mh.evaluation` **must** have `strictNaming: true` set at the source level. 
Without it, the Dispatcher will raise error `177.235`.

```yaml
version: 5
source:
  strictNaming: true
  uid: my-source-code-1.0
```

This requirement applies even if `mh.evaluation` is used only once in the entire SourceCode. 
The `strictNaming` flag ensures that variable names are resolved unambiguously, which is 
necessary for the expression evaluation engine to function correctly.


### Metas

| Meta | Required | Description |
|------|----------|-------------|
| `expression` | yes | Assignment expression in the form `variableName = value` |


### Expression syntax

The expression supports the following forms:

| Form | Example | Description |
|------|---------|-------------|
| String literal (single quotes) | `result = 'done'` | Assigns a string constant |
| String literal (double quotes) | `result = "done"` | Assigns a string constant |
| Numeric literal | `counter = 50` | Assigns a numeric value |
| Variable reference | `outputVar = inputVar` | Copies the value of one variable to another |

The left side of the expression must be a variable name that is either:
- Declared as an output of this process, or
- An existing variable in the current task context (for overwriting).

The right side can be a literal or a reference to any variable visible in the current task context.


### Usage examples

**Setting a constant value:**

```yaml
- code: mh.set-seed
  name: mh.set-seed
  function:
    code: mh.evaluation
    context: internal
  outputs:
    - name: dataSeed
      nullable: true
  metas:
    - expression: dataSeed = '50'
```

**Copying a variable value:**

This is useful for forwarding results between processes, especially across 
`mh.exec-source-code` boundaries where the output variable name must match 
the child SourceCode's declared output:

```yaml
- code: mh.copy-result
  name: mh.copy-result
  function:
    code: mh.evaluation
    context: internal
  metas:
    - expression: finalResult = intermediateResult
```

**Setting a completion marker:**

A common pattern after a fan-out/fan-in section to signal that the process completed:

```yaml
- code: mh.set-done
  name: Set completion status
  function:
    code: mh.evaluation
    context: internal
  metas:
    - expression: decompose-result = "done"
```

**Initializing a list for downstream processing:**

```yaml
- code: mh.evaluation2
  name: mh.evaluation2
  function:
    code: mh.evaluation
    context: internal
  outputs:
    - name: ricList
      nullable: true
  metas:
    - expression: ricList = 'RLAW251,RLAW411'
```

