
# SourceCode DSL (.mhsc)

## Table of contents

- [Overview](#overview)
- [File extension and integration](#file-extension-and-integration)
- [Grammar](#grammar)
- [Source declaration](#source-declaration)
- [Variables block](#variables-block)
- [Processes](#processes)
  - [Block form](#block-form)
  - [Function reference](#function-reference)
  - [Inputs and outputs](#inputs-and-outputs)
  - [Variable modifiers](#variable-modifiers)
  - [Process attributes](#process-attributes)
- [Conditions](#conditions)
- [SubProcesses](#subprocesses)
- [Templates and for-loops](#templates-and-for-loops)
- [Parameterized identifiers](#parameterized-identifiers)
- [Constants (def)](#constants-def)
- [Meta declarations](#meta-declarations)
- [Include directive](#include-directive)
- [Comments](#comments)
- [Known limitations](#known-limitations)
- [Additional notes](#additional-notes)
- [Template limitations](#template-limitations)
- [Complete example](#complete-example)

- [to Index](Home)
- [to SourceCode](source-code)

## Overview

The `.mhsc` (MetaHeuristic SourceCode) format is an ANTLR4-based DSL that provides an 
alternative to YAML for authoring SourceCode definitions. It parses directly into 
`SourceCodeData.SourceCodeGraph` — the same in-memory representation produced by the YAML 
parser — with no intermediate serialization step.

The DSL is designed to eliminate the verbosity and deep nesting problems of YAML-based 
SourceCode, especially for workflows with repetitive multi-level structures. Features like
`for` loops, `template` definitions, and parameterized identifiers (`{L}`, `{L+1}`) allow 
patterns that would require hundreds of lines of YAML to be expressed concisely.

## File extension and integration

SourceCode DSL files use the `.mhsc` extension. The parser is registered as 
`EnumsApi.SourceCodeLang.mhsc` and wired into `SourceCodeGraphFactory`, so `.mhsc` files
can be used anywhere YAML SourceCode files are accepted.

## Grammar

The full ANTLR4 grammar is maintained in the Metaheuristic repository:

[MhSourceCode.g4](https://github.com/sergmain/metaheuristic/blob/master/apps/commons/src/main/antlr4/ai/metaheuristic/ai/dispatcher/source_code/graph/mhsc/MhSourceCode.g4)

## Source declaration

Every `.mhsc` file contains a single `source` declaration with a UID string and optional 
flags:

````
source "my-source-code-1.0" (strict, clean, instances = 3) {
    // variables, processes, templates, for-loops
}
````

Access control restricts which company groups can use this SourceCode:

````
source "edition-maker-5.0.26" (strict, ac = "ric411,test,cons") {
    // ...
}
````

The `type` option attaches a classification label to the SourceCode:

````
source "my-pipeline-1.0" (type = "data-pipeline") {
    // ...
}
````

Multiple options can be combined:

````
source "my-batch-1.0" (strict, clean, type = "batch-processing", instances = 5) {
    // ...
}
````

The UID string may include an optional version suffix after the last `-` character.
The version suffix must match the pattern `\d+(\.\d+)*` — one or more dot-separated 
numeric segments (e.g. `1`, `1.0`, `1.0.0`, `42.69.1337`). This version is used for 
sorting when the system selects the latest SourceCode among versions sharing the same 
base uid. A uid without a version suffix is treated as the lowest version.

See [SourceCode UID versioning](source-code#sourcecode-uid-versioning) for details.

Source options:
- `strict` — enables strict naming validation
- `clean` — marks the source code as clean (deletes output variables on re-run)
- `instances = N` — sets the number of instances
- `ac = "group1,group2"` — access control groups (comma-separated list)
- `type = "some-type"` — free-form classification string (e.g. `"batch-processing"`, `"experiment"`). Optional; stored in `SourceCodeStoredParamsYaml.type`

## Variables block

The `variables` block declares source-level inputs, outputs, globals, and inline variable 
groups:

````
variables {
    <- inputVar1, inputVar2: type=task, ext=".txt"
    -> outputVar: type=result, ext=".json"
    global globalVar1, globalVar2
    inline myGroup {
        key1 = "'value1'"
        key2 = "'value2'"
    }
}
````

- `<-` declares inputs
- `->` declares outputs
- `global` declares global variable references
- `inline` declares inline variable groups (key-value maps)

## Processes

### Block form

Processes are declared with the `:=` operator, specifying a process code, function 
reference, and a block of attributes:

````
mhdg-rg.read-project-task := internal mhdg-rg.read-project-task {
    meta projectCode = "projectCode"
    -> projectTask: type=task, ext=".txt"
    timeout 60
}
````

The process code (left of `:=`) becomes `processCode` in the graph. By default, 
`processName` equals `processCode` unless overridden with `name`.

### Function reference

Functions are referenced by their code. Prefix with `internal` for internal functions:

````
// External function
my-process := mhdg-rg.call-cc-1.0.4 { ... }

// Internal function
my-process := internal mh.nop { ... }
````

### Inputs and outputs

Both use the same variable definition syntax. Inputs use `<-`, outputs use `->`:

````
<- projectCode, reqJson0: ext=".json", ancestorStack?
-> topLevelReqs: type=requirement, ext=".jsonl",
   parentId: type=parent-id, ext=".txt"
````

The `?` suffix is shorthand for `nullable`.

### Variable modifiers

Variable modifiers follow the variable name after a `:` separator:

- `type=<id>` — variable type
- `ext="<string>"` — file extension
- `nullable` — variable may be null
- `array` — variable is an array
- `parentContext` — use parent context for variable
- `sourcing=<id>` — data sourcing (dispatcher, disk, git, inline)
- `mutable` — allows this variable to be redeclared in subprocess contexts (variables are immutable by default)

Multiple modifiers are separated by commas:

````
varName: type=requirement-id, nullable, ext=".txt"
mutableVar: mutable, ext=".txt"
````

### Process attributes

Inside a process block, the following attributes are supported:

- `name "Display Name"` — human-readable process name
- `params "--flag1 --flag2"` — function parameters string
- `timeout 120` — timeout in seconds before termination
- `cache on` — enable caching (options: `on`, `off`, `omitInline`, `cacheMeta`)
- `tries 3` — number of retries after error
- `tag myTag` — process tag
- `priority -1` — process priority (supports negative values)
- `when <condition>` — conditional execution (see [Conditions](#conditions))
- `pre internal mh.pre-func` — pre-function
- `post internal mh.post-func` — post-function

## Conditions

Conditions use the `when` keyword and support the same expressions as the YAML `condition` 
field. The DSL parses the condition expression and emits a SpEL string:

````
// Bare boolean
when hasObjectives

// Ternary
when hasObjectives ? true : false

// Equality with string comparison
when amendmentStatus == "ACTIVE" ? true : false

// Arithmetic comparison
when currIndex > factorialOf - 1

// Logical operators
when (a && b) || !c
````

Optionally, a skip policy can be specified:

````
when someCondition skip always
````

## SubProcesses

SubProcesses are declared with `sequential`, `parallel`, or `race` blocks inside a process:

````
mh.batch-splitter := internal mh.batch-splitter {
    meta variable-for-splitting = "input-data"
    sequential {
        step1 := internal mh.nop { timeout 10 }
        step2 := some-function { timeout 20 }
    }
}
````

- `sequential` — processes execute in order (maps to `logic: sequential`)
- `parallel` — processes execute in parallel, all must complete (maps to `logic: and`)
- `race` — processes execute in parallel, first to complete wins (maps to `logic: or`)

## Templates and for-loops

Templates define reusable process patterns. For-loops expand patterns with index 
substitution:

````
template processLevel(level) {
    store-req{level} := internal mhdg-rg.store-req {
        <- reqJson{level}
        -> requirementId{level}: type=requirement-id, ext=".txt"
        timeout 60
    }
}

for L in 0 .. 5 {
    @processLevel(L)
}
````

Templates are called with `@templateName(args)` inside subprocess blocks or for-loops.

## Parameterized identifiers

Identifiers can include parameterized segments that are resolved during for-loop expansion:

- `{L}` — substitutes the loop variable value
- `{L+1}` — substitutes value + offset
- `{L-1}` — substitutes value - offset

For example, `requirementId{L+1}` inside a loop where `L=2` resolves to `requirementId3`.

## Constants (def)

The `def` keyword declares source-level constants that can be referenced with `${name}`
syntax anywhere an identifier is expected. This is especially useful for centralizing 
function version numbers so they only need to be updated in one place.

````
source "mhdg-rg-1.0.0" (strict) {
    def call_cc_ver = "1.0.4"
    def read_project_ver = "1.0.7"

    top_level_task := mhdg-rg.call-cc-${call_cc_ver} {
        <- projectCode, projectTask
        -> topLevelReqs: type=requirement, ext=".jsonl"
        timeout 120
    }

    read_project := mhdg-rg.read-project-${read_project_ver} {
        <- projectCode
        timeout 60
    }
}
````

Key points:

- `def` declarations are source-level only (inside the `source { }` block, alongside 
  variables and processes)
- The value can be a quoted string (`"1.0.4"`) or a bare identifier
- References use `${name}` syntax, which is distinct from template parameter 
  substitution (`{L}`, `{L+1}`)
- `${name}` references are resolved both in identifier positions (e.g. function codes 
  like `mhdg-rg.call-cc-${call_cc_ver}`) and inside quoted string values (e.g. 
  `meta expression = "synthetic = ${synthetic_var}"`)
- Constants are resolved by the visitor during transpilation — they are purely textual 
  substitutions, not SpEL expressions
- `def` can appear anywhere in the source body (before or after processes), though by 
  convention definitions should be placed at the top

## Meta declarations

Meta entries are key-value pairs. The inline form (no braces) and block form (with braces)
are both supported:

````
// Inline form (most common)
meta rg-mode = "task",
     variable-for-output = "topLevelReqs"

// Block form
meta {
    rg-mode = "task",
    variable-for-output = "topLevelReqs"
}
````

Meta keys can be any identifier, including keywords like `variables` or `expression`.

## Comments

Both line comments and block comments are supported:

````
// This is a line comment

/* This is a
   block comment */
````

## Include directive

The `include` directive allows `.mhsc` source files to incorporate content from 
**part files** (`.mhscp` extension). This reduces duplication when multiple SourceCode 
definitions share common process definitions, templates, or variable blocks.

### Part files

Part files use the `.mhscp` extension (MetaHeuristic SourceCode Part). A part file is 
a text fragment of `.mhsc` content — it is not a standalone SourceCode definition and 
has no `source` wrapper. Part files are placed in the same directory as the `.mhsc` 
source files within a bundle.

### Syntax

Inside a `source { }` block, use the `include` directive with a part name (without 
extension):

````
source "my-pipeline-test-1.0" (strict, type = "data-pipeline") {
    def call_cc_ver = "1.0.4"
    include "shared-pipeline-body"
}
````

The resolver looks for a file named `shared-pipeline-body.mhscp` in the same directory 
as the source file.

### Example

Given these files in the `source-codes/` directory:

**`shared-pipeline-body.mhscp`** (part file):
````
variables {
    <- projectCode
}

mh.evaluation := internal mh.evaluation {
    -> synthetic: ext=".txt"
    meta expression = "synthetic = true"
}

template processLevel(L) {
    store-req-{L} := internal store-req {
        <- reqJson{L}
        timeout 60
    }
}
````

**`my-pipeline-test-1.0.mhsc`** (source file):
````
source "my-pipeline-test-1.0" (strict) {
    def call_cc_ver = "1.0.4"
    include "shared-pipeline-body"

    mh.batch-splitter := internal mh.batch-splitter {
        meta variable-for-splitting = "data"
        sequential {
            @processLevel(0)
        }
    }
}
````

**`my-pipeline-prod-1.0.mhsc`** (source file):
````
source "my-pipeline-prod-1.0" (strict) {
    def call_cc_ver = "1.0.4"
    include "shared-pipeline-body"

    mh.batch-splitter := internal mh.batch-splitter {
        meta variable-for-splitting = "data"
        sequential {
            @processLevel(0)
            @processLevel(1)
            @processLevel(2)
        }
    }
}
````

Both source files share the same variables, evaluation process, and template 
definitions from the part file, while defining their own DAG nesting structure.

### Resolution

Includes are resolved as **textual substitution at bundle-packing time**. The bundler 
replaces each `include "name"` line with the content of the corresponding `.mhscp` 
file, preserving indentation. The fully expanded `.mhsc` text is what gets stored in 
the `MH_SOURCE_CODE` database table — the stored content is self-sufficient and contains 
no `include` directives.

Part files (`.mhscp`) are not included in the bundle zip and are not uploaded to the 
dispatcher. They exist only as authoring-time artifacts.

### Key points

- Part files use the `.mhscp` extension
- The `include` directive takes only the part name, without extension
- Part files must be in the same directory as the source file that includes them
- Includes can be nested (a part file can include another part file)
- Circular includes are detected and rejected
- Maximum nesting depth is 10
- `def` constants defined in the `source` block are available in included content 
  (since includes are resolved before parsing, and `def` declarations are processed 
  during the visitor pass over the fully expanded text)
- The `include` directive is only supported at the top level inside `source { }` blocks

## Known limitations

- Colon (`:`) is not allowed in identifiers. Function codes that use colons (e.g. 
  `mh.multiply:1.2`) must use underscores instead (`mh.multiply_1.2`). The colon character 
  is reserved as the variable modifier separator.

## Additional notes

### Globals-only variables block

The `variables` block may contain only `global` declarations without any `<-` or `->` 
entries. This is valid when a source code consumes only global variables and has no 
source-level inputs or outputs:

````
variables {
    global mh_int_0, mh_int_1, mh_int_5
}
````

### Outputs without modifiers

Variable modifiers (`type`, `ext`, `nullable`, etc.) are optional. A bare variable name 
is valid in both `<-` and `->` declarations:

````
variables {
    <- currIndex, inputValue, factorialOf
    -> factorialResult
}
````

### Processes with no inputs or outputs

A process block is not required to have `<-` or `->` declarations. A process may contain 
only meta entries, conditions, or other attributes. This is common for evaluation processes 
that operate on variables already in scope:

````
mh.evaluation0 := internal mh.evaluation {
    when currIndex > factorialOf - 1
    meta expression = "factorialResult = inputValue"
}
````

### Condition without ternary

Conditions do not require the ternary `? true : false` suffix. Arithmetic and logical 
comparisons work as standalone condition expressions:

````
// Ternary form (explicit)
when hasObjectives ? true : false

// Comparison form (no ternary needed)
when currIndex > factorialOf - 1
when currIndex < factorialOf
````


## Template limitations

Template calls (`@name(args)`) can only appear inside subprocess blocks (`sequential`, 
`parallel`, `race`) or `for` loops. They **cannot** be used at the top level of a 
`source` body. This is because the grammar defines `sourceElement` as one of `defDecl`, 
`variablesBlock`, `metasBlock`, `processDecl`, `templateDecl`, or `forLoop` — but not 
`templateCall`.

Additionally, while template arguments accept literal integers and strings (not just loop 
variables), standalone template calls with arbitrary arguments like the following are 
**not valid** at the source level:

````
// NOT VALID at source level
@initVar(1, 0)
@initVar(2, 1)
@initVar(3, 5)
````

To use template calls with arbitrary arguments, wrap them in a subprocess block:

````
mh.nop-init := internal mh.nop {
    sequential {
        @initVar(1, 0)
        @initVar(2, 1)
        @initVar(3, 5)
    }
}
````

Note that wrapping in a subprocess changes the `taskContextId` — the template-expanded 
processes will execute in a child context rather than the top-level context. This matters 
when downstream processes at the top level need to reference the variables created by 
these template-expanded processes.

## Complete example

A batch-processing workflow with sequential subprocesses:

````
source "trafaret-image-1.0.10-411" {

    variables {
        <- input-data
    }

    mh.batch-splitter := internal mh.batch-splitter {
        meta variable-for-splitting = "input-data",
             output-variable = "var-batch-item"
        priority 10000
        sequential {
            trafaret := trafaret-4.3.10 {
                params "--region RLAW411"
                <- var-batch-item: array
                -> var-after-trafaret: type=processed-file-type, nullable, ext=".xml",
                   var-processing-status: type=item-processing-status-type, ext=".txt"
                timeout 180
            }

            image-converter := image-converter-4.2.8 {
                name "Convert images in document"
                params "--dpi 150 --max-width 140 --max-height 250"
                <- var-after-trafaret: nullable, ext=".xml"
                -> var-image-processed-file: type=image-processed-file-type, nullable, ext=".xml"
                timeout 180
            }
        }
    }

    mh.batch-result-processor := internal mh.batch-result-processor {
        name "batch result processor"
        -> var-batch-result: type=batch-result, ext=".zip",
           var-batch-status: type=batch-status, ext=".txt"
        meta batch-type-processed-file = "processed-file-type, image-processed-file-type"
    }
}
````

This wiki page was created completely by Opus 4.6
