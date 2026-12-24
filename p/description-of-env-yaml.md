
# Description of env.yaml config file, version 5

## Table of contents

- [Schemas](#schemas)
- [Definition](#definition)
- [Structure](#structure)
- [Cores and groups of cores](#cores-and-groups-of-cores)
- [Range expression](#range-expression)
- [Quotas](#quotas)
- [Integrity checks](#integrity-checks)

- [to description of env.yaml, version 1](/p/description-of-env-yaml-v1)
- [to Index](Home)


### Schemas

Env schema v1 - [https://docs.metaheuristic.ai/schemas/env-schema-v1.json](https://docs.metaheuristic.ai/schemas/env-schema-v1.json)  
Env schema v2 - [https://docs.metaheuristic.ai/schemas/env-schema-v2.json](https://docs.metaheuristic.ai/schemas/env-schema-v2.json)
Env schema v3 - [https://docs.metaheuristic.ai/schemas/env-schema-v3.json](https://docs.metaheuristic.ai/schemas/env-schema-v3.json)

### Definition

env.yaml is the config file of a Processor: the environments it runs Functions with, its local storages and git mirrors,
the cores it runs Tasks on, and its quotas.

The Processor reads env.yaml from its own directory, `<processorPath>/env.yaml`, when it starts. If that file doesn't
exist, the Processor first copies the default env.yaml there - from the location set by `mh.processor.default-env-yaml-file`
(a path, or a `classpath:` / `file:` resource). In standalone mode MH supplies a built-in env.yaml instead.

An env.yaml of an older version (1 - 4) is still read - it is upgraded to version 5 automatically.

### Structure

```yaml
version: 5
envs:
  - code: java-25
    exec: java -Dfile.encoding=UTF-8 -jar
    verify:
      run: true
      params: --version
  - code: python-3
    exec: python3
disk:
  - code: input-dir
    path: /dataset/input-dir
mirrors:
  https://github.com/sergmain/metaheuristic.git: /git-mirror/mh/metaheuristic.git
cores:
  - code: main
    tags: stat
coreGroups:
  - code: 'proc-{1..10}'
    tags: rg, nrvv
  - code: 'gpu-{01..04}'
    tags: gpu
quotas:
  disabled: true
```

Top-level fields in env.yaml:   
- version - the version of the format, 5
- envs - list of the environments for running Functions:
    - code - the code of the env; a Function names it in its `env`
    - exec - the command line that runs a Function of this env. MH appends to it the Function's file, the Function's
      params and, as the last argument, the absolute path to the Task's params file
    - verify - an optional check of the env when the Processor starts:
        - run - true: the Processor runs `exec` with `params` once at start, and terminates when the command fails
        - params - the arguments of that run, e.g. `--version`
        - responsePattern, expectedResponse - declared, not used by MH yet
- disk - list of the local storages for Variables with `sourcing: disk`:
    - code - the code of the storage, which a Variable names
    - path - the directory of the storage
- mirrors \<key-value\> - the url of a remote git repository (key) and the local directory with its mirror (value). 
    A git-sourced Function from that repository is taken from the mirror. So in this string:

```text
https://github.com/sergmain/metaheuristic.git: /git-mirror/mh/metaheuristic.git
```
    https://github.com/sergmain/metaheuristic.git - remote git's url
    /git-mirror/mh/metaheuristic.git - local directory of git's repository

- cores - list of single cores, see [Cores and groups of cores](#cores-and-groups-of-cores)
- coreGroups - list of groups of cores, see [Cores and groups of cores](#cores-and-groups-of-cores)
- quotas - see [Quotas](#quotas)

### Cores and groups of cores

Every core requests Tasks from the Dispatcher on its own, so the number of cores is the number of Tasks the Processor
runs in parallel. The cores are defined in two lists, both optional - a Processor may define all its cores with
coreGroups only:

- cores - single cores:
    - code - the code of the core. It is also the name of the core's directory, `<processorPath>/<code>`, where the core
      keeps its Tasks. The code is taken as it is - braces are not expanded here
    - tags - comma-separated list of tags of this core
- coreGroups - groups of cores:
    - code - a code with one [range expression](#range-expression); every number of the range gives one core
    - tags - comma-separated list of tags, the same for every core of the group

When env.yaml is read, every group is replaced with the cores it stands for: the Processor works only with single
cores - first the cores of `cores`, in their order, then the cores of every group, in the order of the groups. The
sample above gives 15 cores: main, proc-1 ... proc-10, gpu-01 ... gpu-04.

### Range expression

The code of a group carries exactly one range expression in braces:

- `{from..to}` - every number from `from` to `to`, both included: `proc-{1..10}` gives proc-1, proc-2, ... proc-10
- `{n}` - one number: `proc-{11}` gives proc-11
- a bound written with a leading zero pads every number with zeros to the width of the wider bound, as bash does:
  `proc-{01..10}` gives proc-01, proc-02, ... proc-10, and `proc-{01..100}` gives proc-001 ... proc-100. 
  This form keeps the codes of existing cores such as proc-01 - a core with another code is a new core for the Dispatcher
- the text before and after the braces is kept: `gpu-{1..2}-a` gives gpu-1-a, gpu-2-a
- the numbers are ASCII digits without a sign, `from` must not be greater than `to`, a number can't exceed 2147483647
- a group's code without braces stands for one core

Write the code in quotes, as in the samples - `{` has a meaning of its own in YAML.

### Quotas

Quotas limit which Tasks the Dispatcher assigns to the Processor:

- disabled - true: quotas aren't applied
- defaultValue - the quota of a Task without a tag, or whose tag has no entry in `values`. 
  Must not be 0 while quotas are enabled
- limit - the Processor gets one more Task only while the quotas of the Tasks it already has plus the quota of the
  new Task stay within `limit`
- values - list of quotas per tag:
    - tag - the tag of a Task
    - amount - the quota of a Task with this tag
    - processingTime - optional schedule when `amount` applies, in the format of [Schedule](/p/description-of-dispatcher-yaml#schedule); 
      outside the schedule, a Task with this tag gets `defaultValue`

### Integrity checks

env.yaml is refused while it is read, with an exception naming the reason, when:

- quotas are enabled (`disabled` isn't true) and `defaultValue` is 0
- the range expression of a group is malformed - errors `01.133.010` ... `01.133.040`
- definitions of cores overlap: the code of a core is defined more than once in `cores` and `coreGroups` together - error
  `01.135.010`, which lists every such code. For example, `cores: proc-1` together with the group `proc-{1..10}`, or the
  groups `proc-{1..5}` and `proc-{4..8}`. Codes overlap only when they are equal: proc-01 and proc-1 are two different cores
- a key isn't part of the format, e.g. a mistyped `coreGrups`
