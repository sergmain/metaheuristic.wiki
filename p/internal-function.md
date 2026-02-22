
# Internal function

## Table of contents

- [Definition](#definition) 
- [mh.batch-splitter](#batch-splitter) 
- [mh.batch-line-splitter](#batch-line-splitter) 
- [mh.batch-result-processor](#batch-result-processor)
- [mh.aggregate](#aggregate)
- [mh.evaluation](#evaluation)
- [mh.exec-source-code](#exec-source-code)
- [mh.permute-variables-and-hyper-params](#permute-variables-and-hyper-params)
- [mh.experiment-result-processor](#experiment-result-processor)
- [mh.nop](#nop)
- [mh.finish](#finish)

 
- [to Index](Home)


### Definition

Internal functions are a special kind of Function that execute directly on the Dispatcher side, 
not on the Processor. Unlike regular Functions (which are .jar, .py, or script files executed by the Processor 
in a Task directory), internal functions run within the Dispatcher's JVM process and have direct access 
to the database and Spring services.

Internal functions are identified in SourceCode by `context: internal` in the function definition:

```yaml
processes:
  - code: mh.batch-splitter
    name: mh.batch-splitter
    function:
      code: mh.batch-splitter
      context: internal
```

Internal functions read and write Variables through the Dispatcher's variable services rather than 
through the file-based mechanism used by regular Functions on the Processor side.

They are typically used for orchestration tasks such as splitting input data into batches, 
aggregating results, managing sub-processes, and other operations that require direct access 
to the execution context graph and task state.

Custom internal functions can be registered as Spring `@Service` beans implementing the 
`InternalFunction` interface. The function code returned by `getCode()` is used to match the 
function reference in SourceCode yaml.


### batch-splitter
Full description of [mh.batch-splitter](internal-function-batch-splitter)


### batch-line-splitter
Full description of [mh.batch-line-splitter](internal-function-batch-line-splitter)


### batch-result-processor
Full description of [mh.batch-result-processor](internal-function-batch-result-processor)


### aggregate
`mh.aggregate` collects output variables from all sub-tasks created by a splitter and combines 
them into a single aggregated variable. It is used after a splitter's subProcesses complete, 
to gather per-item results into one variable for downstream processing.

Configuration uses the `variables` meta to specify which variable name to aggregate:

```yaml
- code: mh.aggregate
  name: mh.aggregate
  function:
    code: mh.aggregate
    context: internal
  metas:
    - variables: varStatisticsResult
  outputs:
    - name: varAggregatedResult
      ext: .zip
```

The aggregated output is a ZIP archive containing all individual variable values. 
This is typically used in combination with `mh.batch-line-splitter` or `mh.batch-splitter`.


### evaluation
Full description of [mh.evaluation](internal-function-evaluation)


### exec-source-code
Full description of [mh.exec-source-code](internal-function-exec-source-code)


### permute-variables-and-hyper-params
Full description of [mh.permute-variables-and-hyper-params](internal-function-permute-variables-and-hyper-params)


### experiment-result-processor
Full description of [mh.experiment-result-processor](internal-function-experiment-result-processor)


### nop
Full description of [mh.nop](internal-function-nop)


### finish
Full description of [mh.finish](internal-function-finish)
