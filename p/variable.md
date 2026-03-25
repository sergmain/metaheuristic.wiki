
# Variable

## Table of contents

- [Definition](#definition)
- [Variable vs Global variable](#variable-vs-global-variable)
- [Variable fields](#variable-fields)
- [Creation](#creation)
- [Visibility and scope](#visibility-and-scope)
  - [taskContextId hierarchy](#taskcontextid-hierarchy)
  - [Variable lookup algorithm](#variable-lookup-algorithm)
  - [parentContext modifier](#parentcontext-modifier)
  - [Visibility across nested ExecContexts](#visibility-across-nested-execcontexts)
- [strictNaming mode](#strictnaming-mode)
- [Nullable variables](#nullable-variables)
- [Output variable initialization](#output-variable-initialization)
- [Variable naming rules](#variable-naming-rules)
- [Variable modifiers in MHSC DSL](#variable-modifiers-in-mhsc-dsl)
- [External sourcing](#external-sourcing)

- [to Index](Home)

## Definition

Variable in Metaheuristic is any data stored in Metaheuristic's database, identified by its name 
and optionally typed. Variables are the primary mechanism for passing data between processes in a 
SourceCode workflow.

At the database level (the `Variable` bean), each variable has these key fields:
- `name` — the variable name
- `execContextId` — which Execution Context this variable belongs to
- `taskContextId` — the context within the DAG where this variable was created
- `inited` — whether the variable has been assigned a value
- `nullified` — whether the variable was explicitly set to null (only valid when `nullable` is true)
- `variableBlobId` — reference to the actual data content

## Variable vs Global variable

Variables come in two forms:

- **Variable** — scoped to a single Execution Context. Created when processes produce 
  outputs, or when the Execution Context is initialized from SourceCode inputs.
- **Global variable** — shared across all Execution Contexts. Created via the Dispatcher 
  web console and referenced by name in the `global` section of the SourceCode's variables 
  block.

## Variable fields

At the SourceCode definition level (`SourceCodeParamsYaml.Variable`), each variable has:

- `name` — identifier, must match `^[A-Za-z_][A-Za-z0-9_]*$` when `strictNaming` is enabled
- `sourcing` — where data comes from: `dispatcher` (default), `disk`, `git`, or `inline`
- `type` — optional type identifier (e.g., `requirement-content`, `task`, `boolean`)
- `ext` — file extension for download links (e.g., `.txt`, `.json`, `.jsonl`)
- `nullable` — if true, the variable may have no value at runtime
- `array` — if true, the variable holds an array of values
- `parentContext` — if true, the variable is created in the parent context instead of the current one
- `mutable` — if true, the variable can be reassigned in sub-contexts
- `git` — Git sourcing configuration (repo, branch, commit)
- `disk` — disk sourcing configuration (code, mask)

## Creation

### Global variable creation

Global variables can be created at the Dispatcher web console: 
[http://localhost:8080/dispatcher/variable/variables]()

Two options for creating Global variables:
- Upload a file and assign a name
- Upload a descriptor defining a Global variable on external storage (Metaheuristic does not 
  control the content of such variables)

### Runtime variable creation

During Execution Context initialization, variables declared in the SourceCode are created:
- **Source-level inputs** are created at `TOP_LEVEL_CONTEXT_ID` and initialized from 
  uploaded data or external sourcing
- **Source-level outputs** are created at `TOP_LEVEL_CONTEXT_ID` as uninitialized placeholders
- **Process-level outputs** are created by `VariableTxService.initOutputVariables()` when a 
  task reaches the INIT state. Each task creates its own output variables at its own 
  `taskContextId` using exact-context lookup (not parent-walk). This ensures that parallel 
  tasks in the same subprocess don't accidentally share output variables.

## Visibility and scope

### taskContextId hierarchy

Every variable is stored with a `taskContextId` that defines its position in the execution 
context hierarchy. The `taskContextId` format uses comma-separated numbers, with `#` for 
instance suffixes and `|` for ancestor segments:

- `1` — top-level context (`TOP_LEVEL_CONTEXT_ID`)
- `1,2` — second level
- `1,2,5` — third level (a subprocess inside level 2)
- `1,2,5#0`, `1,2,5#1` — instances within `1,2,5` (parallel or batch-expanded tasks)
- `1,2,5|1#0` — with ancestor path (nested subprocess execution)
- `1,2,5,6|1|0#2` — deeply nested with multiple ancestor segments

### Variable lookup algorithm

When a process needs an input variable, Metaheuristic searches using 
`findVariableInAllInternalContexts()`. This method walks **up** the context hierarchy from 
the task's `taskContextId` until it finds a matching variable:

1. Check exact `taskContextId` match (both in-memory `ExecContextVariableState` and DB)
2. Check `#`-suffixed siblings at the same `processContextId` (e.g., searching from `1,2,5` 
   will also find variables at `1,2#1`)
3. Check `|`-suffixed descendants (ancestor path variations)
4. Move to parent context by removing the last comma-separated segment (e.g., `1,2,5` → `1,2` → `1`)
5. Repeat until the top-level context is reached

This upward walk means that a variable created at the top level is visible to all processes 
deeper in the DAG. A variable created inside a subprocess is visible to sibling processes in 
the same subprocess, and to any deeper nested processes, but NOT to processes above it.

**Important distinction:** This broad lookup is used for **input** variables only. For output 
variable initialization, an exact-context match is used to ensure each task creates its own 
outputs.

### parentContext modifier

When a variable is declared with `parentContext: true` (or `parentContext` modifier in MHSC), 
the output variable is created one level up in the context hierarchy instead of at the task's 
own `taskContextId`. This is useful in `parallel` (and) subprocesses where you want the 
output to be directly visible to processes outside the parallel block without relying on the 
context walk.

### Visibility across nested ExecContexts

When `mh.exec-source-code` launches a nested Execution Context, variables are transferred 
explicitly:

- **Into the nested ExecContext:** Input variables from the calling task are copied into the 
  nested ExecContext at `TOP_LEVEL_CONTEXT_ID`. The mapping is positional — the Nth input of 
  the calling process maps to the Nth input of the nested SourceCode.
- **Out of the nested ExecContext:** After the nested ExecContext completes, its output 
  variables (at `TOP_LEVEL_CONTEXT_ID`) are copied back as the calling task's output 
  variables. If a nullable output in the nested ExecContext was `nullified`, this is 
  preserved during the copy.

Variables do NOT automatically flow between nested ExecContexts — only explicitly declared 
inputs and outputs are transferred.

## strictNaming mode

The `strictNaming` flag (set at the SourceCode level, or via `strict` in MHSC) enables 
validation of variable and process names. When `strictNaming` is `true`:

- All variable names (source-level inputs/outputs and process-level inputs/outputs) must 
  match the pattern `^[A-Za-z_][A-Za-z0-9_]*$` — letters, digits, and underscores only, 
  starting with a letter or underscore. Hyphens and dots are NOT allowed in variable names 
  under strict mode.
- `strictNaming` is **required** when using the `mh.evaluation` internal function, because 
  the SpEL expression engine expects variable names that are valid identifiers.
- `strictNaming` is **required** when using process conditions (`when` clauses), because 
  conditions reference variables by name in SpEL expressions.

If `strictNaming` is false (or not set), variable names are not validated and can contain 
any characters, but `mh.evaluation` and conditions cannot be used safely.

In MHSC files, the `strict` flag in the source declaration enables `strictNaming`:
```
source "my-source-1.0" (strict) {
    ...
}
```

## Nullable variables

A variable can be declared as nullable, meaning it may legitimately have no value at runtime. 
In MHSC, this is indicated with the `?` shorthand or the `nullable` modifier:

```
<- ancestorStack1?
-> objectiveResult: type=objective-result, nullable, ext=".jsonl"
```

When a nullable output variable has no value assigned by its producing function:
- The variable's `nullified` field is set to `true`
- The variable's `inited` field is set to `true` (it IS initialized — to null)

When a downstream process tries to read a nullable input that was nullified, the system 
throws `VariableIsNullException` in `storeToFileWithTx()`. Functions that accept nullable 
inputs must handle this case, typically by checking the variable state before attempting to 
read its content.

## Output variable initialization

Output variables are created by `VariableTxService.initOutputVariables()` during task 
initialization. Key behaviors:

- Each task creates its own output variables at its own `taskContextId`
- An exact-context lookup (not parent-walk) is used to check for existing variables, 
  ensuring that parallel tasks (e.g., batch-expanded `#`-suffixed tasks) don't accidentally 
  reuse each other's output variables
- If a task is reset and re-executed, existing outputs in `taskOutputs` are preserved 
  (idempotency)
- The `parentContext` modifier shifts the creation context one level up

## Variable naming rules

Variable names follow different rules depending on the `strictNaming` setting:

- **With `strictNaming: true`**: names must match `^[A-Za-z_][A-Za-z0-9_]*$`
- **Without strictNaming**: no validation is applied

Process codes (not variable names) follow a different pattern and allow hyphens and dots 
(e.g., `mhdg-rg.store-req-0`).

## Variable modifiers in MHSC DSL

In the `.mhsc` format, variable modifiers follow the variable name after a `:` separator:

```
varName: type=requirement-id, nullable, ext=".txt"
```

Available modifiers:
- `type=<id>` — variable type
- `ext="<string>"` — file extension
- `nullable` — variable may be null (can also use `?` shorthand)
- `array` — variable is an array
- `parentContext` — use parent context for variable creation
- `sourcing=<id>` — data sourcing (dispatcher, disk, git, inline)

## External sourcing

Global variables and regular variables can be configured with external sourcing:

### Git sourcing

Variable content is initialized by checking out from a Git repository on the Processor side:

```yaml
sourcing: git
git:
  repo: https://github.com/sergmain/metaheuristic.git
  branch: master
  commit: b25331edba72a1a901634212ac55752238fd2dd5
```

### Disk sourcing

Variable content is provided as a file that must be accessible to the Processor:

```yaml
sourcing: disk
disk:
  code: storage-code
  mask: '*'
```

The `disk/code` field must match a metadata `disk/code` entry in the 
[env.yaml file](/p/description-of-env-yaml#structure). For example:

```yaml
disk:
- code: storage-code
  path: /dataset/input-dir
envs:
  python-3: python3
  java-11: java -jar
mirrors:
  https://github.com/sergmain/metaheuristic.git: /git-mirror/mh/metaheuristic.git
```

