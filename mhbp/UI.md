[To table of content](table-of-content)


## User Interface (UI)

User interface of MHBP is implemented with Angular. Source code for UI can be found at [https://github.com/sergmain/mhbp-angular](https://github.com/sergmain/mhbp-angular)

For development purpose, a target URL of MHBP, which is being used to connect MHBP back-end, is http://localhost:8080/rest/v1/

A pre-compiled UI can be accessed at [https://amhbp8080.metaheuristic.ai](https://amhbp8080.metaheuristic.ai)
> this instance of UI is required MHBP to be deployed at localhost and port 8080. This is default values for MHBP.

For changing IP address of MHBP which will be used by UI you need to change Angular's environment file at [https://github.com/sergmain/mhbp-angular/blob/main/src/environments/environment.ts](https://github.com/sergmain/mhbp-angular/blob/main/src/environments/environment.ts)

This Angular application is stateless and doesn't require Node.js for running. After compiling, JavaScript files from dist directory can be copied to any HTTP-compatible server.
More info about deployment:
- https://angular.io/guide/deployment
- https://stackoverflow.com/questions/51129053/how-to-run-the-dist-folder-on-local-machine-in-angular-6


