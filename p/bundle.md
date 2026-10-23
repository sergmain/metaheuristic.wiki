
# Bundle

- [to Index](Home)

## Table of contents

- [Definition](#definition)
- [Bundle configuration](#bundle-configuration)
- [Bundle item types](#bundle-item-types)
- [Directory structure](#directory-structure)
- [Structure inside bundle.zip](#structure-inside-bundlezip)
- [Function configuration inside Bundle](#function-configuration-inside-bundle)
- [SourceCode configuration inside Bundle](#sourcecode-configuration-inside-bundle)
- [Packaging a Bundle](#packaging-a-bundle)
- [Uploading a Bundle](#uploading-a-bundle)
- [Git-based Bundles](#git-based-bundles)
- [Signing with private key](#signing-with-private-key)
- [Example](#example)


## Definition

A Bundle is a packaging mechanism that allows grouping multiple Functions, SourceCodes, API schemes, and Auth configurations into a single deployable unit (zip archive). Instead of uploading Functions and SourceCodes individually, a Bundle lets you package everything together and upload it to the Dispatcher in one step.

A Bundle is described by a configuration file `mh-bundle.yaml` (default name) which defines what items are included and where they are located relative to the bundle root directory. A custom filename can be used with the `-b` command-line option of the packaging tool — for example, `bundle-cfg.yaml` or `bundle-edition-stat-short-cfg.yaml`. This allows maintaining multiple bundle configurations in the same directory to produce different bundles from overlapping sets of items.


## Bundle configuration

The Bundle configuration file is named `mh-bundle.yaml` (default) and has the following structure:

```yaml
version: 1
bundleConfig:
  - path: fn-edition-maker
    type: function
  - path: fn-aggregate-statistics
    type: function
  - path: source-codes
    type: sourceCode
```

Each entry in `bundleConfig` list has two fields:
- `path` - relative path to the directory containing the item(s)
- `type` - type of the item, one of: `function`, `sourceCode`, `auth`, `api`


## Bundle item types

A Bundle can contain items of the following types:

- `function` - a Function with its `mh-function.yaml` configuration and optional source files (jars, python scripts, etc.). Each function directory must contain a `mh-function.yaml` file. See [Function](/p/function) for details on function configuration.
- `sourceCode` - SourceCode YAML definitions. The directory can contain multiple `.yaml`/`.yml` files, each defining a separate SourceCode. See [SourceCode](/p/source-code) for details.
- `auth` - authentication configuration YAML files.
- `api` - API scheme configuration YAML files.

For `function` type, the packaging tool searches for `mh-function.yaml` files recursively within the specified path. For `sourceCode`, `auth`, and `api` types, all `.yaml`/`.yml` files (except `mh-function.yaml`) within the specified path are processed.


## Directory structure

A typical Bundle directory layout looks like this:

```
my-bundle/
  mh-bundle.yaml
  fn-edition-maker/
    mh-function.yaml
    edition-maker.jar
  fn-aggregate-statistics/
    mh-function.yaml
    statistics-aggregator.jar
  fn-get-list-of-edition-pairs/
    mh-function.yaml
    get-list-of-edition-pairs-2.0.3.py
  source-codes/
    source-code-workflow-1.yaml
    source-code-workflow-2.yaml
```

Each function directory contains a `mh-function.yaml` file (version 2 format) and the function's executable file (if sourcing is `dispatcher`). SourceCode directories contain one or more YAML files with SourceCode definitions.



## Structure inside bundle.zip

When a Bundle is packaged into a zip archive, the archive must **not** contain a top-level wrapping directory. The bundle configuration file and all item directories must be at the root level of the zip.

Correct structure inside `bundle.zip`:

```
bundle.zip
  bundle-cfg.yaml           (or mh-bundle.yaml)
  fn-call-cc/
    mh-function.yaml
    src/
      mhdg-rg-call-cc.jar
    assets/
      mhdg_mcp_server.py
      rg_tools.py
      rg_service.py
  source-codes/
    mhdg-rg-1.0.0.yaml
```

Incorrect structure (has a wrapping directory):

```
bundle.zip
  my-bundle/                <-- WRONG: extra top-level directory
    bundle-cfg.yaml
    fn-call-cc/
      ...
```

When a function uses `src` and `assetDir` fields in `mh-function.yaml`, the executable file is placed in the `src/` subdirectory and additional assets (scripts, configs) are placed in the `assets/` subdirectory within the function directory.


## Function configuration inside Bundle

Inside a Bundle, each function is configured with a `mh-function.yaml` file (note: this is different from the standalone `function.yaml` format). The configuration uses version 2 format:

```yaml
version: 2
function:
  code: edition-maker-5.0.27
  env: java-17
  file: edition-maker.jar
  sourcing: dispatcher
  type: edition-maker
  metas:
    - mh.task-params-version: 2
```

Another example with Python function:
```yaml
version: 2
function:
  code: get-list-of-edition-pairs:2.0.3
  type: get-list-of-edition-pairs
  env: python-3
  sourcing: dispatcher
  file: get-list-of-edition-pairs-2.0.3.py
  metas:
    - mh.task-params-version: 1
```

Another example with Java function using `src` and `assetDir`:
```yaml
version: 2
function:
  code: mhdg-rg.call-cc:1.0
  env: java-25
  file: mhdg-rg-call-cc.jar
  src: src
  assetDir: assets
  metas:
    - mh.task-params-version: 2
  sourcing: dispatcher
  type: mhdg-rg.call-cc
```

Fields:
- `code` - unique code of the Function
- `env` - reference to environment configured at Processor side in [env.yaml](/p/description-of-env-yaml)
- `file` - name of executable file located in the same directory as `mh-function.yaml`
- `sourcing` - `dispatcher` (downloaded from Dispatcher) or `git` (downloaded from git repository)
- `type` - freely defined type identifier
- `metas` - list of key-value metadata entries
- `params` - optional command-line parameters for the function
- `src` - subdirectory for source files, defaults to `src`


## SourceCode configuration inside Bundle

SourceCode YAML files placed in directories with `type: sourceCode` are standard SourceCode configurations. Multiple SourceCode files can be placed in a single directory. All `.yaml` and `.yml` files in the specified path (recursively) will be processed and registered at the Dispatcher.


## Packaging a Bundle

The `package-bundle` application is used to create a Bundle zip archive. Run it from the directory containing `mh-bundle.yaml`:

```
java -jar /mh-root/metaheuristic/apps/package-bundle/target/package-bundle.jar
```

Command-line options:

- `-b`, `--bundle` - path to bundle configuration file. Default: `mh-bundle.yaml`
- `-key`, `--private-key` - path to private key file for signing function content (optional)
- `-repo`, `--git-repo` - URL of git repository (optional, for git-based bundles)
- `-branch`, `--git-branch` - branch of git repository (required if `--git-repo` is specified)
- `-commit`, `--git-commit` - commit in git repository (required if `--git-repo` is specified)
- `-path`, `--git-path` - path in git repository to directory with `mh-bundle.yaml` (optional)

The tool validates all items (functions, source codes, auth, api), packages them, computes checksums, and produces a zip file named `bundle-<current-date>.zip` in the working directory.


## Uploading a Bundle

A Bundle can be uploaded to the Dispatcher via REST API. The user must have either `MAIN_ASSET_MANAGER` or `ADMIN` role.

**Upload from file:**
```
curl -u user:password -F "file=@bundle-2025-01-15.zip" http://localhost:8080/rest/v1/dispatcher/bundle/bundle-upload-from-file
```

**Upload from git repository:**
```
curl -u user:password -d "repo=https://github.com/example/repo.git&branch=main&commit=HEAD&path=common-bundle" http://localhost:8080/rest/v1/dispatcher/bundle/bundle-upload-from-git
```

When the Dispatcher receives a Bundle, it unpacks the zip archive, reads `mh-bundle.yaml`, and processes each item in order:
1. **Functions** — each function directory is located by its `mh-function.yaml` file, validated, and registered at the Dispatcher. If sourcing is `dispatcher`, the function's executable file is stored for later distribution to Processors.
2. **SourceCodes** — each YAML file in SourceCode directories is parsed and registered as a new SourceCode in the Dispatcher.
3. **API schemes** — API configuration YAML files are parsed and registered.
4. **Auth configs** — authentication configuration YAML files are parsed and registered.

The upload returns an `UploadingStatus` response containing lists of error and info messages about the processing result.


## Git-based Bundles

Instead of packaging functions from local files, a Bundle can reference a git repository. In this case, the tool clones the repository, reads the bundle configuration from the specified path, and packages functions with git sourcing information.

```
java -jar package-bundle.jar --git-repo https://github.com/example/repo.git --git-branch main --git-commit HEAD --git-path common-bundle
```

The tool takes its working directory as the base directory: the clone and the `bundles/` output are created there. Run a git-based packaging from an empty scratch directory outside every git working tree - never from a checkout of the repository being bundled, or the tool clones that repository into itself.

When using git sourcing, the `--git-branch` value must be a plain branch name (e.g., `main`), not a remote reference (e.g., `origin/main`). Function signing with a private key is not supported for git-sourced bundles.


## Signing with private key

To sign function content in a Bundle, provide a private key file:

```
java -jar package-bundle.jar --private-key /path/to/private-key.txt
```

The tool computes SHA256 checksums of function archives and signs them using SHA256WithSignature algorithm. The signature is stored alongside the checksum in the function configuration. For details on generating key pairs, see [Gen keys](/p/gen-keys).

Note: signing is only supported for `dispatcher`-sourced functions, not for git-sourced ones.


## Example

Here is a real-world example of a Bundle structure:

`mh-bundle.yaml`:
```yaml
version: 1
bundleConfig:
  - path: fn-aggregate-statistics
    type: function
  - path: fn-edition-maker
    type: function
  - path: fn-get-list-of-edition-pairs
    type: function
  - path: fn-filter-lines-for-ric
    type: function
  - path: source-codes
    type: sourceCode
```

`fn-edition-maker/mh-function.yaml`:
```yaml
version: 2
function:
  code: edition-maker-5.0.27
  env: java-17
  file: edition-maker.jar
  sourcing: dispatcher
  type: edition-maker
  metas:
    - mh.task-params-version: 2
```

`fn-aggregate-statistics/mh-function.yaml`:
```yaml
version: 2
function:
  code: aggregate-statistics:2.3
  env: java-17-4g
  file: statistics-aggregator.jar
  sourcing: dispatcher
  type: aggregate-statistics
  metas:
    - mh.task-params-version: 2
```

The `source-codes/` directory contains multiple SourceCode YAML files that define processing workflows using the functions declared above.

To package this bundle:
```
cd /path/to/bundle-directory
java -jar /mh-root/metaheuristic/apps/package-bundle/target/package-bundle.jar
```

This produces a `bundle-<date>.zip` file ready for upload to the Dispatcher.
