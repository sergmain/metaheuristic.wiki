
# Computational model

## Table of contents

- [Overview](#overview)
- [Mapping to a Turing machine](#mapping-to-a-turing-machine)
  - [Tape](#tape)
  - [Read/write head](#readwrite-head)
  - [States](#states)
  - [Transition function](#transition-function)
  - [Halt condition](#halt-condition)
- [Beyond the basic Turing machine](#beyond-the-basic-turing-machine)
  - [Dynamic graph modification](#dynamic-graph-modification)
  - [Parallel execution](#parallel-execution)
- [Turing completeness argument](#turing-completeness-argument)
- [Comparison with other workflow systems](#comparison-with-other-workflow-systems)

- [to Index](Home)
- [to Concept, architecture](concept-architecture)

## Overview

Metaheuristic (MH) is a distributed task execution engine that models computational
workflows as directed acyclic graphs (DAGs). The system's execution model maps directly
onto the formal definition of a Turing machine, and extends it with capabilities such as
dynamic graph modification and parallel execution.

This page describes the formal correspondence between MH's execution model and a Turing
machine, and establishes that MH is Turing-complete.

## Mapping to a Turing machine

A Turing machine consists of five components: a tape (unbounded memory), a read/write head,
a finite set of states, a transition function, and a halt condition. Each of these has a
direct counterpart in MH.

### Tape

The tape in MH is the set of Variables stored in the system. Variables are persistent,
addressable by name, and readable/writable by any Process that declares them as inputs
or outputs. Unlike a classical Turing machine's linear tape, MH's variable store is
random-access — any Variable can be read or written without sequential traversal. The
set of Variables is unbounded; new Variables can be created by any Process during execution.

### Read/write head

The read/write head corresponds to the currently executing Process. At any point during
execution, a Process reads its declared input Variables and writes its declared output
Variables. The "head position" is determined by which Variables are currently being accessed.

### States

Each Process has a finite state machine governing its lifecycle:
NONE → INIT → IN_PROGRESS → FINISHED | ERROR | SKIPPED.

The overall execution state of a DAG is the combination of all Process states. This is a
finite set for any given SourceCode definition.

### Transition function

The Dispatcher's event loop serves as the transition function. It evaluates which Processes
are ready to execute based on three criteria:

1. Upstream dependencies are satisfied (required input Variables are available).
2. The Process's `when` condition evaluates to true (via SpEL).
3. The current states of sibling and parent Processes permit execution.

Given the current state of all Processes and the current content of all Variables, the
transition function deterministically selects the next Process to execute.

### Halt condition

Execution halts when all terminal Processes in the DAG reach a final state (FINISHED,
ERROR, or SKIPPED). There is no explicit "accept" or "reject" — the computation's result
is the final state of its output Variables.

## Beyond the basic Turing machine

MH's execution model extends the basic Turing machine in two significant ways.

### Dynamic graph modification

A standard Turing machine has a fixed transition table defined before execution begins.
MH's internal Functions can modify the execution graph at runtime:

- `mh.exec-source-code` spawns an entirely new sub-DAG during execution. A SourceCode
  can invoke itself recursively (demonstrated by the factorial example in the codebase).
- `mh.batch-splitter` and `mh.batch-line-splitter` create parallel execution branches
  that did not exist in the original graph definition.
- `mh.permute-values-of-variables` and `mh.permute-variables` generate combinatorial
  execution paths at runtime.
- Custom internal Functions can implement arbitrary graph manipulation logic.

This capability is analogous to a Universal Turing Machine — a machine that can read a
description of another Turing machine from its tape and simulate it. In MH,
`mh.exec-source-code` reads a SourceCode definition and executes it as a sub-computation
within the current execution context.

### Parallel execution

A classical Turing machine is sequential. MH runs multiple Processes concurrently across
distributed Processors. The `parallel` construct (logic: and) executes all branches and
waits for all to complete. The `race` construct (logic: or) executes all branches and
proceeds when any one completes. This maps more closely to a non-deterministic Turing
machine or a Parallel Random Access Machine (PRAM).

## Turing completeness argument

A system is Turing-complete if it can compute any computable function. MH satisfies this
requirement through the following capabilities:

1. **Arithmetic and logic**: `mh.evaluation` with SpEL expressions can perform arbitrary
   arithmetic, string operations, comparisons, and boolean logic.
2. **Conditional branching**: The `when` condition on any Process provides if/else control
   flow based on Variable values.
3. **Unbounded storage**: Variables provide storage with no fixed upper limit. New Variables
   can be created during execution.
4. **Recursion**: `mh.exec-source-code` allows a SourceCode to invoke itself with different
   Variable bindings, providing unbounded recursion. The factorial SourceCode
   (`mh-factorial-recursion`) in the codebase demonstrates this.
5. **Iteration**: Recursion via `mh.exec-source-code` combined with conditional termination
   via `when` provides loop equivalence.

These five capabilities are sufficient to simulate any Turing machine. Therefore MH is
Turing-complete.

## Comparison with other workflow systems

Most workflow orchestration systems (Apache Airflow, Prefect, Dagster, Luigi) define
static DAGs — the graph structure is fixed at definition time and cannot change during
execution. They are not Turing-complete on their own; their computational power comes
from the external code (Python functions, shell scripts) that their tasks invoke.

Systems with custom DSLs (Nextflow, Snakemake, WDL, CWL) are similarly constrained.
Nextflow's channel-based dataflow model allows reactive composition but cannot rewrite
the graph at runtime. WDL's `scatter` provides data-dependent parallelism but not
arbitrary graph modification.

AWS Step Functions (Amazon States Language) comes closer — its `Choice` states provide
branching and `Map` states provide dynamic iteration. However, a Step Function cannot
invoke itself recursively or modify its own state machine definition during execution.

MH differs from all of these in a fundamental way: the execution engine itself is
Turing-complete, independent of the Functions it executes. Even if every Function were a
no-op (like `mh.nop`), the combination of `mh.evaluation`, `mh.exec-source-code`, `when`
conditions, and Variable manipulation provides sufficient computational power to express
any computable function.
