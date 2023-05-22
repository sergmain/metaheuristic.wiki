[To table of content](table-of-content)

## Quick start

## Prerequisites: 
#### Java Development Kit (JDK) 17

To run Metaheuristic you have to have jdk 17 installed \
Right now, there isn't any known bug which restricts to use certain JDK.
   
[AdoptiumJDK (AKA OpenJDK) 17](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot) \
[Zulu JDK 17](https://www.azul.com/downloads/?version=java-17-lts)  

If java was already installed, you can check the current version with command:
```text
java --version
```  

#### Git
Right now, installed git is required. You can check git with
```text
git --version
```  

## Steps

1. Create a temporary dir for MHBP, i.e. /mhbp-home
   It'll be /mhbp-home in following text.

1. Run commands:
    ```text
    git clone https://github.com/sergmain/mhbp.git
    ```

    ```text
    mvnw clean package -f pom.xml -Dmaven.test.skip=true
    ```

    ```text
    java -jar -Xms1g -Xmx1g -Dfile.encoding=UTF-8 -Dmhbp.home=/mhbp_home target/mhbp.jar
    ```
    > **-Dmhbp.home=/mhbp_home** must point to full path of dir, created in step 1.


1. Access MHBP at https://amhbp8080.metaheuristic.ai \
   login - q \
   password - 123

1. Press 'Dispatcher' at the top menu.  

2. Press 'Company' button.

3. Create a new company 'My company'   

1. Go to 'Accounts' and create a new account, after creating an account select roles ROLE_MANAGER, ROLE_ADMIN. 

1. Re-log in with created account

2. Create a new authentication for your API - https://github.com/sergmain/mhbp/wiki/Authentication-of-APIs

1. Create a definition of your API - https://github.com/sergmain/mhbp/wiki/APIs
    > !!! The value of field /scheme/auth/code must be the same as in your /auth/code authentication definition. 

    > For testing purpose any API end-point can be used. Only one requirement is to use GET or POST based API.
      MHBP has built-in a stub API for such testing. It can be accessed at http://localhost:8080/rest/v1/provider/simple/stub/question


1. Create a definition of your Knowledge Base - https://github.com/sergmain/mhbp/wiki/Knowledge-Bases

1. In the left panel select 'Evaluation' menu and create a new evaluation by using newly created API and KB - https://github.com/sergmain/mhbp/wiki/Evaluations

1. The result of evaluation is shown at 'Sessions'. More info about sessions - https://github.com/sergmain/mhbp/wiki/Sessions






