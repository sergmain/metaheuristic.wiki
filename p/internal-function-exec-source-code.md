
# Internal function mh.exec-source-code

## Table of contents

- [Definition](#definition)
- [Metas](#metas)
- [Input/output mapping](#inputoutput-mapping)
- [Nullable inputs](#nullable-inputs)
- [Usage example](#usage-example)
- [Recursive patterns](#recursive-patterns)
- [Lifecycle](#lifecycle)

- [to Index](Home)
- [to list of Internal functions](internal-function)

### Definition

`mh.exec-source-code` launches a separate SourceCode as a child ExecContext from within a running process. 
This creates a full independent execution environment for the child SourceCode, with its own task graph, 
variables, and lifecycle.

The child SourceCode is identified by the `source-code-uid` meta. It must be registered in the 
Dispatcher before execution.


### Metas

| Meta | Required | Description |
|------|----------|-------------|
| `source-code-uid` | yes | UID of the child SourceCode to execute |


### Input/output mapping

Variables are mapped strictly by **position**, not by name:

**Calling process:**
```yaml
inputs:
  - name: my-project-code      # → child variables.inputs[0]
  - name: my-data               # → child variables.inputs[1]
outputs:
  - name: my-result             # ← child variables.outputs[0]
```

**Child SourceCode:**
```yaml
variables:
  inputs:
    - name: project-code        # ← from calling inputs[0]
    - name: data                # ← from calling inputs[1]
  outputs:
    - name: result              # → to calling outputs[0]
```

The names `my-project-code` and `project-code` are unrelated — only their positions matter. 
This means the child SourceCode is fully self-contained with its own internal variable naming.

The number of inputs and outputs in the calling process must match the number declared in the 
child SourceCode's `variables` section.


### Nullable inputs

If a variable in the calling process is nullified (declared as `nullable: true` and not assigned 
a value), it is passed as null into the corresponding child input variable. The child SourceCode's 
input variable must also be declared as `nullable: true` to accept it:

**Calling process:**
```yaml
inputs:
  - name: project-code
  - name: parent-id       # nullable, may be null for top-level
```

**Child SourceCode:**
```yaml
variables:
  inputs:
    - name: project-code
    - name: parent-id
      nullable: true
```


### Usage example

```yaml
- code: run-sub-pipeline
  name: Run sub-pipeline
  function:
    code: mh.exec-source-code
    context: internal
  inputs:
    - name: project-code
    - name: input-data
  outputs:
    - name: pipeline-result
      ext: .txt
  metas:
    - source-code-uid: my-sub-pipeline-1.0
  timeoutBeforeTerminate: 600
```

The child SourceCode `my-sub-pipeline-1.0` must be registered in the Dispatcher. It will receive 
`project-code` as its first input and `input-data` as its second, and its first output will be 
written back to `pipeline-result`.


### Recursive patterns

A SourceCode can call itself recursively via `mh.exec-source-code`. The child SourceCode uid in the 
`source-code-uid` meta references the same SourceCode that contains the calling process.

Each recursion level creates a new, independent ExecContext with its own task graph. The recursion 
terminates when a process in the child SourceCode produces output that prevents further recursion — 
for example, when a splitter receives empty input and creates no sub-tasks, or when the recursive call 
is an [optional step](describing-conditions#an-optional-step) whose condition no longer holds.

Example — factorial-style tail recursion:

**SourceCode `mh-factorial-recursion-1.17`:**
```yaml
version: 5
source:
  strictNaming: true
  uid: mh-factorial-recursion-1.17
  variables:
    inputs:
      - name: currIndex
      - name: inputValue
      - name: factorialOf
    outputs:
      - name: factorialResult
  processes:
    - code: do-work
      function:
        code: my-worker-function
      inputs:
        - name: currIndex
        - name: inputValue
      outputs:
        - name: workResult
          ext: .txt
        - name: nextIndex
          ext: .txt
      timeoutBeforeTerminate: 60
    - code: recurse
      function:
        code: mh.exec-source-code
        context: internal
      inputs:
        - name: nextIndex       # → child inputs[0] = currIndex
        - name: workResult      # → child inputs[1] = inputValue
        - name: factorialOf     # → child inputs[2] = factorialOf
      outputs:
        - name: subResult       # ← child outputs[0] = factorialResult
          ext: .txt
      metas:
        - source-code-uid: mh-factorial-recursion-1.17
      timeoutBeforeTerminate: 600
    - code: set-result
      function:
        code: mh.evaluation
        context: internal
      metas:
        - expression: factorialResult = subResult
```

Note how the calling `inputs` map by position to different names in the child: 
`nextIndex` → `currIndex`, `workResult` → `inputValue`. The names are independent; 
only position matters.

> **Note:** When using `mh.evaluation`, the SourceCode must have `strictNaming: true`.


### Lifecycle

1. The Dispatcher resolves the child SourceCode by `source-code-uid`.
2. A new ExecContext is created for the child SourceCode.
3. Input variables are copied from the parent task context to the child ExecContext's input variables, 
   mapped by position. Nullified inputs are initialized as null in the child.
4. The child ExecContext executes independently (its own task graph, scheduling, etc.).
5. When the child ExecContext completes, its output variables are copied back to the parent task's 
   output variables, mapped by position.
6. The parent task resumes and the next process in the parent SourceCode can reference the output.

If the child ExecContext fails, the error propagates to the parent task.

While the child runs, the parent task stays IN_PROGRESS and holds no thread: the Dispatcher completes it when the child ends.

- **An output the child didn't write.** A child that finishes without having written every output its SourceCode declares 
  ends with an error, and so does the parent task. An ExecContext without a parent is not checked this way.
- **A child that is gone.** When the child ExecContext was deleted, the parent task ends with an error instead of waiting.
- **Stop and start.** Stopping an ExecContext stops every ExecContext below it, whatever the depth; starting it starts them 
  again.

