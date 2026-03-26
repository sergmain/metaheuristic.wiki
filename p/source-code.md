
# Source code

## Table of contents

- [SourceCode UID versioning](#sourcecode-uid-versioning)
- [General Source code](#general-source-code)
- [Process condition field](#process-condition-field)
- [SpEL template resolution in process metas](#spel-template-resolution-in-process-metas)
- [Batch specific Source code](#batch-specific-source-code)
- [Experiment specific Source code](#experiment-specific-source-code)

- [to Index](Home)
- [SourceCode DSL (.mhsc)](source-code-dsl)

## General Source code

SourceCode schema v1 - [https://docs.metaheuristic.ai/schemas/source-code-schema-v1.json](https://docs.metaheuristic.ai/schemas/source-code-schema-v1.json)  
SourceCode schema v2 - [https://docs.metaheuristic.ai/schemas/source-code-schema-v2.json](https://docs.metaheuristic.ai/schemas/source-code-schema-v2.json)  
SourceCode schema v3 - [https://docs.metaheuristic.ai/schemas/source-code-schema-v3.json](https://docs.metaheuristic.ai/schemas/source-code-schema-v3.json)  

### SourceCode UID versioning

A SourceCode `uid` may include a version suffix for sorting and selection purposes. 
The version suffix is the portion after the last `-` character in the uid, and it must 
follow the pattern `\d+(\.\d+)*` — one or more dot-separated numeric segments.

Valid examples:
- `mhdg-rg-flat-1.0.0` — base uid `mhdg-rg-flat`, version `1.0.0`
- `my-pipeline-42.69.1337` — base uid `my-pipeline`, version `42.69.1337`
- `my-source-code-2` — base uid `my-source-code`, version `2`
- `my-source-code-1.0` — base uid `my-source-code`, version `1.0`
- `my-source-code-1.0.0.1` — base uid `my-source-code`, version `1.0.0.1`
- `my-source-code` — valid uid with no version (treated as the lowest version when sorting)

The version suffix is used when the system needs to find the latest SourceCode among 
multiple versions sharing the same base uid. SourceCodes are grouped by their base uid 
(the uid with the version suffix stripped), and within each group the version segments 
are compared lexicographically (segment by segment, numerically). A uid without a version 
suffix is always treated as the lowest version in its group.

There is no limit on the number of version segments or on the numeric value of each segment.

### Source-level `type` field

The `source` block supports an optional `type` field — a free-form string that classifies 
the SourceCode (e.g. `"batch-processing"`, `"experiment"`, `"data-pipeline"`). The value 
is stored in `SourceCodeStoredParamsYaml.type` and propagated through the creation path 
(`SourceCodeService.createSourceCode`, `BundleService.uploadFromFile`).

The field is `@Nullable` — when omitted, `type` is `null`. No validation is performed on 
the value; it is purely informational metadata.

YAML example:

````yaml
version: 6
source:
  uid: my-source-code-1.0
  type: batch-processing
  processes:
    - code: process-1
      name: process-1
      function:
        code: function-01
      # ...
````

MHSC equivalent (see [SourceCode DSL](source-code-dsl)):

````
source "my-source-code-1.0" (type = "batch-processing") {
    process-1 := function-01 {
        // ...
    }
}
````


## Process condition field

Processes in SourceCode can have a `condition` field that controls whether the process 
executes or is skipped based on a variable's runtime value. Conditions support Boolean 
variable references, equality comparisons, Integer comparisons, and SpringEL ternary 
expressions.

Full documentation: [Describing conditions](describing-conditions)

## SpEL template resolution in process metas

Process metas support `{{expression}}` placeholders that are resolved at task creation time
using Spring Expression Language (SpEL) against MH variables. This eliminates duplication
when subProcesses repeat identical structures with only variable name suffixes changing.

For example, a meta value `variable-for-parentId: parentId{{level}}` resolves to
`parentId1` when the MH variable `level` has value `1`, and `parentId2` when `level` is `2`.

Arithmetic expressions are supported inside placeholders, so `check-objectives-{{level + 1}}`
resolves to `check-objectives-1` when `level` is `0`.

Only metas within `SourceCodeParamsYaml.Process#metas` (which end up in `TaskParamsYaml.task.metas`)
are evaluated. Top-level SourceCode metas are not affected.

If a placeholder references a variable that does not exist, the placeholder is left unchanged
in the output.

### Example

````yaml
subProcesses:
  logic: sequential
  processes:
    - code: process-requirements
      function:
        code: requirement-processor:1.0
      metas:
        - variable-for-parentId: parentId{{level}}
        - variable-for-reqJson: reqJson{{level}}
        - check-step: check-objectives-{{level + 1}}
````

When the variable `level` equals `2`, the metas resolve to:

````yaml
metas:
  - variable-for-parentId: parentId2
  - variable-for-reqJson: reqJson2
  - check-step: check-objectives-3
````

This allows YAML anchors to be used for process definitions that differ only in level-specific
variable names, significantly reducing SourceCode duplication for deeply nested subProcesses.


## Batch specific Source code

````yaml
source:
  instances: 10
  uid: source-code-for-batch-processing-1.4
  variables:
    startInputAs: input-data
  processes:
    - code: mh.batch-splitter
      name: mh.batch-splitter
      function:
        code: mh.batch-splitter
        context: internal
      metas:
        - variable-for-splitting: input-data
        - output-is-dynamic: true
        - output-variable: var-batch-item
      cache:
        enabled: true
      tags: tag1, tag2        
      priority: -1
      subProcesses:
        logic: sequential
        processes:
          - code: batch-1
            name: batch 1
            function:
              code: batch-function:1.0
            inputs:
              - name: var-batch-item
                array: true
            outputs:
              - name: var-processed-file-1
                type: batch-item-processed-file
              - name: var-processing-status-1
                type: batch-item-processing-status
              - name: var-item-mapping-1
                type: batch-item-mapping
    - code: mh.batch-result-processor
      name: batch result processor
      function:
        code: mh.batch-result-processor
        context: internal
      outputs:
        - name: var-batch-result
          type: batch-result
        - name: var-batch-status
          type: batch-status
      metas:
        - result-file-extension: .zip
version: 2
````

For batch processing you have to use two specific internal functions:
 - mh.batch-splitter 
 - mh.batch-result-processor


## Experiment specific Source code
