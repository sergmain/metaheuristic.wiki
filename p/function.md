
# Function

- [to Index](Home)

## Table of contents

- [Schemas](#schemas)
- [Definition](#definition)
- [Configuration](#configuration)
- [Directory structure](#directory-structure)
- [Asset directory](#asset-directory)
- [Metadata](#metadata)
- [Packaging](#packaging)
- [Uploading](#uploading)


### Schemas

Function schema v1 - [https://docs.metaheuristic.ai/schemas/function-schema-v1.json](https://docs.metaheuristic.ai/schemas/function-schema-v1.json)  
Function schema v2 - [https://docs.metaheuristic.ai/schemas/function-schema-v2.json](https://docs.metaheuristic.ai/schemas/function-schema-v2.json)  


### Definition

A processing entity which is configured, packaged, and uploaded to the Dispatcher, and is being run at Processor is a Function.
Function can be executable application, .jar file, python notebook, 
file in any scripting language. It can be 'curl' command to request external url, send e-mail and so on.
  

From a delivery point of view, the Function can be provisioned from Dispatcher or from git repository.

### Configuration

Before uploading of Function to Dispatcher, the Function has to be configured with `mh-function.yaml` file.

`mh-function.yaml` for the case with external .py file:
```yaml
version: 2
function:
  code: simple-function-1.2
  env: python-3
  file: some-python-file.py
  params: param1 param2 param3
  src: src
  metas:
  - mh.task-params-version: 1
  sourcing: dispatcher
  type: simple-function
```

> **Version 3 (per-OS `targets`).** As of `version: 3` the single `file`/`src` pair is
> replaced by a `targets` map, so one Function package can carry binaries for several
> operating systems. `version: 2` configs (with `file`/`src`) are still accepted and are
> automatically upgraded to a single `mh-default` target, so existing Functions keep working
> unchanged.

`mh-function.yaml` (version 3) for an interpreter-based Function (one OS-agnostic target):
```yaml
version: 3
function:
  code: simple-function-1.2
  env: python-3
  params: param1 param2 param3
  targets:
    mh-default:
      src: src
      file: some-python-file.py
  metas:
  - mh.task-params-version: 1
  sourcing: dispatcher
  type: simple-function
```

`mh-function.yaml` (version 3) for a native Function with per-OS binaries (e.g. a Go port).
`env` is omitted, since a native binary is executed directly without an interpreter:
```yaml
version: 3
function:
  code: call-cc:1.0
  targets:
    linux_amd64:   { src: bin/linux-amd64,   file: call-cc }
    darwin_arm64:  { src: bin/darwin-arm64,  file: call-cc }
    windows_amd64: { src: bin/windows-amd64, file: call-cc.exe }
  metas:
  - mh.task-params-version: 1
  sourcing: dispatcher
  type: call-cc
```
The Processor detects its own OS/arch at execution time, selects the matching target (falling
back to `mh-default` when no exact key matches) and, for a native binary, restores the
executable bit before launching. `src` paths always use `/` separators (normalised per-OS).

How does it work?
`python-3` is a string reference to environment which is configured at Processor side. Such a configuration is done in [env.yaml file](/p/description-of-env-yaml) 
I.e.
```yaml
envs:
  python-3: /anaconda3/envs/python-3.6/python
```

The final command to execute Function at Processor side will be 
```text
  /anaconda3/envs/python-3.6/python some-python-file.py param1 param2 param3 <full-path-to-file>/params.yaml
```

Fields in `mh-function.yaml`:   
- code - string representation of code of concrete Function, must be unique within Dispatcher   
- env - string reference to environment   
- targets - (version 3+) a map of per-OS deployment targets. Each key is an OS/arch identifier (`linux_amd64`, `linux_arm64`, `windows_amd64`, `windows_arm64`, `darwin_amd64`, `darwin_arm64`) or `mh-default` for an OS-agnostic target. Each value has `src` (directory holding the file, relative to the function directory, default `src`) and `file` (the executable/artifact filename within `src`). The Processor selects the target matching its detected OS/arch, falling back to `mh-default`.   
- file, src - (legacy, version 2) a single executable file and its directory; auto-upgraded to `targets: { mh-default: { src: <src>, file: <file> } }`, so existing `version: 2` Functions keep working.   
- params - parameters for the selected target's file   
- assetDir - optional, directory name containing unspecific asset files that will be copied to the Task's `asset` directory at execution time. See [Asset directory](#asset-directory) section   
- metas - list of key-value pairs for configuration parameters   
-- mh.task-params-version - the version of format of params.yaml file which 
 is the last parameter for executable file
 
> - mh.task-params-version defines which format must be used for params.yaml file which is provided to Function 
 as the last parameter in command line. For details see [description of task's params.yaml config](description-of-task-params-yaml)   
   
- sourcing - enum, possible values - dispatcher, git
   -  dispatcher - Function will be downloaded from Dispatcher   
   - git - Function will be downloaded from git   
- type - a freely defined field   


### Directory structure

A typical Function directory has the following layout:

```
my-function/
+-- mh-function.yaml
+-- src/
    +-- some-python-file.py
```

The `src` directory (configurable via the `src` field, default is `src`) contains the actual executable files of the Function.

For a multi-OS (version 3) Function, each `targets` entry has its own `src` directory, e.g. `bin/linux-amd64/`, `bin/windows-amd64/`; the whole package is zipped and uploaded together, and the Processor picks the directory for its own OS/arch at execution time.

When a Function has an asset directory, the layout looks like:

```
my-function/
+-- mh-function.yaml
+-- src/
|   +-- some-python-file.py
+-- assets/
    +-- model.bin
    +-- config.json
```

At the Task execution time on the Processor, the following directories are created inside the Task's working directory:
- `artifacts` - for task output artifacts and params.yaml files
- `system` - for system files like console output
- `asset` - created only when the Function's config has `assetDir` set; content from Function's asset directory is copied here


### Asset directory

The `assetDir` field in Function config allows specifying a directory with unspecific files (models, configs, reference data, etc.) 
that should be available to the Function at Task execution time.

When a Function has `assetDir` configured:
1. The Processor checks whether the Function's config has `assetDir` set
2. If present, an `asset` directory is created in the Task's working directory alongside `artifacts` and `system` directories
3. The content of the Function's asset directory is copied to the Task's `asset` directory before the Function is executed

Example `mh-function.yaml` with asset directory:
```yaml
version: 2
function:
  code: nlp-processor:1.0
  env: python-3
  file: process.py
  src: src
  assetDir: assets
  metas:
  - mh.task-params-version: 1
  sourcing: dispatcher
  type: nlp
```

This configuration means the `assets/` directory relative to the function directory will be made available in the Task's `asset/` directory at execution time.


`mh-function.yaml` for the case when scripting file is embedded in a config:
```yaml
version: 2
function:
  code: simple-metrics.fit:1.2
  type: fit
  env: python-3
  sourcing: processor
  metas:
    - mh.task-params-version: 1
    - mh.function-params-as-file: true
    - mh.function-params-file-ext: .py
  params: |+
    import sys
    from datetime import datetime

    print(sys.argv)
    print(str(datetime.now()))
```

Fields in this `mh-function.yaml` are almost the same as the previous one, except the following:      
- sourcing - processor . This value tells Processor that it doesn't need to download Function from Dispatcher   
- params - contains the code for executing. Will be stored in file and 
 this file will be executed in defined environment (env field)    
- metas - for this case two additional metas must be configured   
-- mh.function-params-as-file - true, tells that the params field must be evaluated as scripting file   
-- mh.function-params-file-ext - extension for scripting file which will be created at Processor side   



`mh-function.yaml` for the case when Function will be provisioned from git repository:
```yaml
version: 2
function:
  code: simple-metrics.fit:1.2
  type: fit
  file: examples/simple-metrics/functions/simple-metrics-fit.py
  env: python-3
  sourcing: git
  metas:
    - mh.task-params-version: 1
  git:
    repo: https://github.com/sergmain/metaheuristic-assets.git
    branch: master
    commit: 5d809f50e3ccb45688deefd9e1e70f6202d8d18a
```
 
For using git as source of Function, two fields must be defined:            
- sourcing - git . This value tells Processor that Function is stored in git repository   
- git - definition of git, the following additional fields must be specified:     
-- repo - url to git repo   
-- branch - name of branch which will be used   
-- commit - sha256 representation of commit in current branch    


### Metadata
Metadata is being used for configuring a Function. 
Metadata as a solution for a flexible configuration of Function was chosen because in this case we can upgrade 
the code of Metaheuristic without losing backward compatibility. 

Declaration of metadata in Function's config is as follows:
```yaml
version: 2
function:
  code: simple-metrics.fit:1.2
  metas:
    - mh.task-params-version: 1
    - mh.function-supported-os: linux, macos
    - mh.function-params-as-file: true
    - mh.function-params-file-ext: .py
```

Current list of metadata includes: 
- mh.task-params-version -  defines which version of params.yaml must be used for invoking Function. 
    If requested version is below of current default version, a downgrade will be tried
- mh.function-params-as-file - defines that the field 'params' contains actual code of script and 
    must be stored in temporary file. 
- mh.function-params-file-ext - if meta 'mh.function-params-as-file' is defined, extension of temporary file can be specified if needed.
- mh.function-supported-os - if Metaheuristic's Processors are installed in heterogeneous environment (i.e. on windows OS and on Linux ), target OS can be specified.
 Possible values are - windows, linux, macos. Values can be combined in comma-separated list. 
  

### Packaging

Functions are packaged as part of a [Bundle](/p/bundle). A Bundle groups multiple Functions, SourceCodes, and other items 
into a single deployable zip archive. See the [Bundle](/p/bundle) page for details on packaging and directory structure.

Each function directory must contain a `mh-function.yaml` file. The packaging tool searches for `mh-function.yaml` files 
recursively within the paths specified in the bundle configuration.

For signing Functions with a private key, see the [Bundle](/p/bundle) page, section "Signing with private key".


### Uploading
After a Function is prepared as part of a Bundle zip, it has to be uploaded to Dispatcher.  

This can be done via web interface at url [http://localhost:8080/dispatcher/function/functions]()

Other way to upload a Function is to use a REST-based url:      
```text
curl -u q:123 -F "file=@bundle.zip"  http://localhost:8080/rest/v1/dispatcher/function/function-upload-from-file
```
