[To table of content](table-of-content)

## Quick start for MHBP

## Prerequisites: 

You've already done 'Immediate start' steps
 
1. Access MHBP at http://localhost:8080 \
   login - qqq \
   password - 123

2. Press 'MHBP' at the top menu.  

2. Create a new authentication for your API - https://github.com/sergmain/metaheuristic/wiki/Authentication-of-APIs

1. Create a definition of your API - https://github.com/sergmain/metaheuristic/wiki/APIs
    > !!! The value of field /scheme/auth/code must be the same as in your /auth/code authentication definition. 

    > For testing purpose any API end-point can be used. Only one requirement is to use GET or POST based API.
      MHBP has built-in a stub API for such testing. It can be accessed at http://localhost:8080/rest/v1/provider/simple/stub/question

3. At this point you can create a new Scenario

4. For using 'Evaluation' functionality additional steps must be done.

1. Create a definition of your Knowledge Base - https://github.com/sergmain/metaheuristic/wiki/Knowledge-Bases

1. In the left panel select 'Evaluation' menu and create a new evaluation by
using newly created API and KB - https://github.com/sergmain/metaheuristic/wiki/Evaluations

1. The result of evaluation is shown at 'Sessions'. More info about sessions - https://github.com/sergmain/metaheuristic/wiki/Sessions






