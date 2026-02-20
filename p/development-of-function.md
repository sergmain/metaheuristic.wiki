
# Development of Function 

- [to Index](Home)

## Table of contents

- [Definition](#definition)
- [Life-cycle](#life-cycle)
- [Task directory structure](#task-directory-structure)


### Definition

[Function](/p/function) is an executable code which can be run from command-line. It can be python script, 
Spring Boot based application, curl to invoke specific url, and others.

Function has the following life-cycle stages:
- Coded, [packaged](/p/package-a-function) for uploading to Dispatcher
- stored at Dispatcher
- provisioned to Processor
- executed by Processor


### Life-cycle

Processor can be run locally (on the same host as Dispatcher) or on a remote box. 
Processor pulls Tasks from Dispatcher using a pull-based communication model.

The full life-cycle of a Task execution:
1. Processor pulls a Task from Dispatcher
2. Processor prepares input Variables and other assets for running the Task (downloads from Dispatcher, checks out from git, etc.)
3. Processor executes the Function defined in the Task
4. The Function starts in a 'work' directory where all input variables are already available in the 'variable' directory
5. The result of Function execution must be stored by the Function in files defined in params-v2.yaml; the directory for storing output variables is the 'artifacts' directory
6. After successful completion of the Function, Processor transfers the output Variables to Dispatcher and reports readiness for the next Task

For [Internal Functions](/p/internal-function), the execution model is different — they run directly 
on the Dispatcher side and have direct access to the database and Spring services.


### Task directory structure

Before executing a Function, Processor prepares a directory structure in which the Function will be executed.

Execution of Function is a Task in terminology of Metaheuristic.

Task has its own directory with following structure:

Root directory for Task:
\<directory specified in property ''mh.processor.dir'\>/task/\<code of dispatcher's url\>/0/0001


Inside the Task directory there are the following directories:
- variable - input variables for this Function, prepared by Processor before execution
- artifacts - directory where the Function must store any output assets during execution
- system - directory where Metaheuristic stores console output
- global_variable - directory where Global variables are stored before executing a Function
- asset - created only when the Function's config has `assetDir` set; content from Function's asset directory is copied here
