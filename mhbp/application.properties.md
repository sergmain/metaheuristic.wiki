[To table of content](table-of-content)
***

application.properties file is the main config file.
For meaning of quick start there is predefined application.properties , located in https://github.com/sergmain/mhbp/blob/main/src/main/resources/application.properties

There are some methods to redefine default parameters:
  - define OS environment variables
  - create a new application.properties file
  - others

Full documentation on how to configure parameters for application can be found at -  
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html

#### OS environment variables
The easiest way to change properties is to use OS environment variables.

change property mhbp.home: 
```
MHBP_HOME=/mhbp_home_refactoring
```

change property mhbp.threads.queryApi: 
```
MHBP_THREADS_QUERYAPI=4
```

#### Database
The main article about configuring database - [Database](Database)


#### MHBP properties

```properties
mhbp.cors-allowed-origins=http://localhost:4200, http://localhost:8888, http://localhost:8080, https://amhbp8080.metaheuristic.ai

mhbp.ssl-required=false

# password - 123
mhbp.main-password=$2a$10$jaQkP.gqwgenn.xKtjWIbeP4X.LDJx92FKaQ9VfrN2jgdOUTPTMIu
mhbp.main-username=q
```

Globals properties   
- mh.cors-allowed-origins - string, comma separated list of site urls which will be allowed by CORS, 
    i.e. http://acme.com . There isn't default value for this property.
- mhbp.ssl-required - boolean, is ssl/tsl required or simple HTTP request is allowed
- mhbp.main-password - password for user with role ROLE_MAIN_ADMIN. pre-defined password is 123 
 
to encode password the following code can be used:
#### Python
`bcrypt.gensalt(rounds = 10, prefix=b"2a")`
> Source: https://stackoverflow.com/questions/48373718/what-is-the-equivalent-of-java-bcryptpasswordencoder-in-python-cli

#### Java, Spring Boot
```java
@SpringBootApplication
public class EncryptPassword implements CommandLineRunner {

    @Configuration
    public static class Config {
        @Bean
        public PasswordEncoder getPasswordEncoder() {
            return new BCryptPasswordEncoder(10);
        }
    }

    private final PasswordEncoder passwordEncoder;
    public EncryptPassword(PasswordEncoder passwordEncoder) {
        this.passwordEncoder = passwordEncoder;
    }

    public static void main(String[] args) {
        SpringApplication.run(EncryptPassword.class, args);
    }

    @Override
    public void run(String... args) {
        if (args.length==0) {
            System.out.println("EncryptPassword <password>");
            return;
        }
        System.out.println("Passwords:");
        System.out.println("\tplain password:   " + args[0]);
        System.out.println("\tpassword encoded: " + passwordEncoder.encode(args[0]));
   }
}
```
    
