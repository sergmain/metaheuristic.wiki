
# Concept and Architecture

## Table of contents

- [Concept](#concept)
- [Architecture](#architecture)
  - [Dispatcher](#dispatcher)
  - [Processor](#processor)
  - [Communication model](#communication-model)
- [Core abstractions](#core-abstractions)
  - [Function](#function)
  - [SourceCode and ExecContext](#sourcecode-and-execcontext)
  - [Variable](#variable)
  - [Bundle](#bundle)
- [DAG-based execution](#dag-based-execution)
- [Deployment options](#deployment-options)

- [to Index](Home)
- [Computational model (formal)](computational-model)

## Concept

Metaheuristic (MH) is a distributed task-processing engine that implements a Turing-complete computational model. It manages the lifecycle of tasks across a network of workers using a dynamic directed acyclic graph (DAG) as the execution plan.

For a formal analysis of MH as a Turing machine, see [Computational model](computational-model).

MH is designed for workloads where a processing pipeline must be defined declaratively, executed in a deterministic order, and distributed across multiple machines. Common use cases include:

- **Batch processing** — split input data, create tasks for processing each part, aggregate results.
- **Document processing** — legal, regulatory, and requirements document governance through amendment engines with full provenance tracking.
- **Pipeline orchestration** — multi-step workflows where each step is a Function (executable application, script, or AI model invocation) and the DAG defines the execution order and data flow between steps.
- **AI agent coordination** — governance infrastructure where AI agents and human operators work through the same amendment and approval mechanisms.


## Architecture

Metaheuristic has two main modules: **Dispatcher** and **Processor**.

### Dispatcher

The Dispatcher is the central coordination node. It is responsible for:

- Storing and managing SourceCode definitions (the declarative workflow descriptions).
- Creating ExecContexts (runtime instances of a SourceCode) and building the DAG of tasks.
- Assigning tasks to Processors based on availability and capability.
- Storing Variables (the data flowing between tasks) and Function packages.
- Tracking task state transitions (none → planned → assigned → in-progress → finished/error).
- Managing Bundles — packaged deployable units containing Functions, SourceCodes, and configurations.

The Dispatcher exposes a REST API for both Processors (task pull, result delivery) and human operators (Angular-based web interface for monitoring and management).

### Processor

The Processor is the worker node. It is responsible for:

- Pulling tasks from one or more Dispatchers (round-robin when multiple Dispatchers are configured).
- Downloading Function packages and input Variables needed for a task.
- Executing the Function with the task's parameters.
- Uploading output Variables (results) back to the Dispatcher.

The typical deployment is one Dispatcher with N Processors. A Processor can be configured to serve tasks from an unlimited number of Dispatchers.

### Communication model

All communication is **pull-based** — Processors initiate connections to the Dispatcher. Push mode is not supported. This design simplifies network configuration (only the Dispatcher needs to be reachable) and works well behind firewalls and NATs.


## Core abstractions

### Function

A Function is the processing unit that executes on a Processor. It can be:

- An executable application or JAR file.
- A Python script or notebook.
- A script in any language.
- A curl command to an external API.
- An internal function built into the Dispatcher (e.g., `mh.batch-line-splitter`, `mh.aggregate`).

Functions are provisioned either from the Dispatcher (`sourcing: dispatcher`) or from a git repository (`sourcing: git`).

For full details see [Function](function).

### SourceCode and ExecContext

A **SourceCode** is a declarative definition of a processing workflow. It defines which Functions to run, in what order (the DAG structure), what Variables they consume and produce, and how sub-processes branch or iterate.

SourceCode can be written in YAML format or in the [SourceCode DSL (.mhsc)](source-code-dsl) — a concise domain-specific language that compiles to the same DAG structure.

An **ExecContext** is a runtime instance of a SourceCode. When a SourceCode is executed, the Dispatcher creates an ExecContext, builds the DAG, produces tasks, and begins assigning them to Processors.

For full details see [SourceCode](source-code).

### Variable

Variables are the data units that flow between tasks. A task receives input Variables, processes them, and produces output Variables which become inputs for downstream tasks in the DAG.

Variables can be of any type — text, binary files, datasets, model files, metrics, etc.

For full details see [Variables](variable).

### Bundle

A Bundle is a packaging mechanism for deploying multiple Functions, SourceCodes, and configurations to a Dispatcher as a single zip archive. Instead of uploading items individually, a Bundle groups them with a `mh-bundle.yaml` manifest.

For full details see [Bundle](bundle).


## DAG-based execution

The Dispatcher uses a dynamic directed acyclic graph (DAG) to define the execution order of tasks within an ExecContext. Key properties:

- **Dynamic graph modification** — the DAG can be modified at runtime. Internal functions can add new vertices and edges during execution, enabling patterns like batch splitting where the number of parallel tasks is determined by the data.
- **Parallel execution** — tasks at the same level of the DAG (no dependencies between them) can execute in parallel across multiple Processors.
- **Sub-processes** — a SourceCode can define sub-processes that create nested DAG layers, supporting iteration, conditional execution, and hierarchical decomposition.

The current implementation handles tens of thousands of simultaneous tasks. The practical limit on active tasks is determined by the number of available Processors.


## Deployment options

Metaheuristic can be deployed **on-premises** or **in cloud** environments.

- **On-premises** — allows organizations to utilize internal computational resources efficiently (e.g., running batch tasks overnight) and keeps data and intellectual property within the organization's network.
- **Cloud** — Processors can run on cloud VMs, scaling horizontally. The Dispatcher can also be cloud-hosted.
- **Hybrid** — the Dispatcher runs on-premises while Processors run in the cloud, or vice versa. The pull-based communication model makes this straightforward since only the Dispatcher needs a reachable endpoint.

For detailed installation instructions see [Full installation](full-installation) or [Quick start](quick-start).
