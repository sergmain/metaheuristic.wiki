
# Internal function mh.batch-line-splitter

## Table of contents

- [Definition](#definition)
- [Metas](#metas)
- [How it works](#how-it-works)
- [Usage example](#usage-example)
- [Empty input behavior](#empty-input-behavior)
- [Nested splitters](#nested-splitters)
- [Variable scoping in subProcesses](#variable-scoping-in-subprocesses)
- [Collecting results after splitting](#collecting-results-after-splitting)

- [to Index](Home)
- [to list of Internal functions](internal-function)

### Definition

`mh.batch-line-splitter` splits a text variable line-by-line and creates a separate sub-task for 
each group of lines. Each sub-task receives its portion of the input as a variable named by the 
`output-variable` meta, and then executes the `subProcesses` pipeline against that portion.

This is the line-oriented counterpart to `mh.batch-splitter`. While `mh.batch-splitter` works with 
binary/file-based batches, `mh.batch-line-splitter` operates on plain text variables where each line 
represents one work item.


### Metas

| Meta | Required | Description |
|------|----------|-------------|
| `variable-for-splitting` | yes | Name of the input variable containing the text to split |
| `number-of-lines-per-task` | yes | How many lines each sub-task receives. Use `1` for one-item-per-task |
| `output-variable` | yes | Name of the variable created in each sub-task with its portion of lines |
| `output-is-dynamic` | yes | Must be `true` — sub-tasks are created dynamically |
| `is-array` | no | Whether the output variable is an array. Default `false` |


### How it works

1. The splitter reads the text content of the variable named by `variable-for-splitting`.
2. It splits the content into groups of N lines (where N = `number-of-lines-per-task`).
3. For each group, it creates a new task context with a variable named by `output-variable` 
   containing that group's lines.
4. The `subProcesses` pipeline runs sequentially within each task context.
5. All task contexts execute in parallel (each sub-task is independent).

Variables defined outside the splitter (at the parent level) are accessible within subProcesses. 
For example, a variable `decomposition-policy` defined by a prior process at the top level 
can be referenced as an input inside subProcesses without re-declaring it.


### Usage example

Given an input variable `requirement-ids` containing:
```
1001
1002
1003
```

The following SourceCode creates three sub-tasks, each receiving one line:

```yaml
- code: mh.batch-line-splitter
  name: mh.batch-line-splitter
  function:
    code: mh.batch-line-splitter
    context: internal
  metas:
    - number-of-lines-per-task: 1
    - variable-for-splitting: requirement-ids
    - output-is-dynamic: true
    - output-variable: req-id
    - is-array: false
  subProcesses:
    logic: sequential
    processes:
      - code: process-one-item
        function:
          code: my-function
        inputs:
          - name: req-id
        outputs:
          - name: result
            type: result-type
            ext: .txt
        timeoutBeforeTerminate: 60
```

Each sub-task's `req-id` variable contains a single line (e.g. `1001`). The sub-task then 
executes the `subProcesses` pipeline with that value available as an input variable.

A more complete real-world example with multiple sub-steps and caching:

```yaml
- code: mh.batch-line-splitter
  name: mh.batch-line-splitter
  function:
    code: mh.batch-line-splitter
    context: internal
  metas:
    - number-of-lines-per-task: 10
    - variable-for-splitting: varFilteredListOfFiles
    - output-is-dynamic: true
    - output-variable: varBatchItem
    - is-array: false
  tag: stat
  priority: -1
  subProcesses:
    logic: sequential
    processes:
      - code: edition-maker-statistics
        function:
          code: edition-maker-5.0.42
          params: --collect-statistics
        inputs:
          - name: varBatchItem
        outputs:
          - name: varStatisticsResult
            type: output-statistics-type
            ext: .json
        timeoutBeforeTerminate: 36000
        triesAfterError: 0
        tag: stat
        priority: -1
        cache:
          enabled: true
```

Here each sub-task receives 10 lines and processes them in a single function call. 
The `type` field on the output variable is used for variable typing and can be 
referenced by `mh.aggregate` after the splitter completes.


### Empty input behavior

If the input variable is empty or contains no non-blank lines, no sub-tasks are created and the 
splitter completes immediately. This behavior is the natural termination condition when used in 
nested decomposition patterns — when a process produces an empty output, the next-level splitter 
has nothing to split and that branch terminates.


### Nested splitters

Splitters can be nested inside each other's `subProcesses`. This enables multi-level fan-out patterns 
where each sub-task produces output that feeds a deeper splitter:

```yaml
- code: mh.batch-line-splitter
  name: level-1-splitter
  function:
    code: mh.batch-line-splitter
    context: internal
  metas:
    - number-of-lines-per-task: 1
    - variable-for-splitting: ids-level-0
    - output-is-dynamic: true
    - output-variable: id-1
    - is-array: false
  subProcesses:
    logic: sequential
    processes:
      - code: process-level-1
        function:
          code: some-function
        inputs:
          - name: id-1
        outputs:
          - name: ids-level-1
            ext: .txt
        timeoutBeforeTerminate: 60
      - code: mh.batch-line-splitter
        name: level-2-splitter
        function:
          code: mh.batch-line-splitter
          context: internal
        metas:
          - number-of-lines-per-task: 1
          - variable-for-splitting: ids-level-1
          - output-is-dynamic: true
          - output-variable: id-2
          - is-array: false
        subProcesses:
          logic: sequential
          processes:
            - code: process-level-2
              function:
                code: another-function
              inputs:
                - name: id-2
              outputs:
                - name: result-2
                  ext: .txt
              timeoutBeforeTerminate: 60
```

Each level fans out independently. If a sub-task produces an empty output variable, 
the nested splitter creates no sub-tasks and that branch terminates naturally.

This nesting pattern is used for fixed-depth decomposition trees, where the maximum depth is 
determined by the number of nested splitters in the SourceCode. For example, 5 nested splitters 
allow up to 5 levels of decomposition, but any branch can terminate earlier if a process 
produces empty output at that level.


### Variable scoping in subProcesses

Variables follow lexical scoping rules within the splitter hierarchy:

- Variables created by a prior process at the **same or parent level** are visible inside subProcesses.
- Variables created **inside** subProcesses are scoped to that sub-task context and are not visible 
  to sibling sub-tasks or parent processes.
- Each sub-task created by the splitter has its own independent task context.

For example, if `decomposition-policy` is created at the top level by a process before the splitter, 
it can be referenced as an input by any process inside the splitter's subProcesses at any nesting depth.

