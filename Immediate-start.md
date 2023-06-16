---
layout: default
---

# Immediate start

## Table of contents

- [Immediate start](#immediate-start)

- [to Index](/index)


## Immediate start

### Prerequisites for command-line installation


#### Java Development Kit (JDK) 17
To run Metaheuristic from command-line you have to have JDK 17 installed.  
Right now, there isn't any known bug which restricts to use certain JDK.

[Adoptium.net JDK 17](https://adoptium.net/temurin/releases/?version=17)  
[Zulu JDK 17](https://www.azul.com/downloads/?version=java-17-lts&package=jdk#zulu)


#### OPENAI_API_KEY
For evaluation a MHBP functionality related to ChatGPT, OPENAI_API_KEY has to be specified in OS environment
For details, please read https://stackoverflow.com/questions/74672366/how-to-work-with-environment-variables-on-windows-linux


#### Directory for working files
Create directory /mh-home

It can be, actually, any path of directory but you have to make a change in command-line


#### Command-line and others
Command line for launching is:
```commandline
java -Xms1g -Xmx1g -Dfile.encoding=UTF-8 -Dspring.profiles.active=dispatcher,h2 -Dmh.home=/mhbp_home -jar distrib/metaheuristic.jar
```
>if you decided to use different path for working directory, then you have to change a value in -Dmh.home=/mhbp_home to -Dmh.home=< new path >
 
Metaheuristic will be launched on port 8080. So be sure that this port is free.

Upload exported before a backup:

- go to directory docs-dev/mhbp and launch a script 'curl-mhbp-backup-import'

access http://localhost:8080/
- login: qqq
- password: 123



