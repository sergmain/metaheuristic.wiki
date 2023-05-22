[To table of content](table-of-content)

#### Database
The current supported database are H2 and mysql. MariaDB should work as well.
We strongly recommend to use mysql/mariadb for real testing, i.e. using OpenAI's 'evals' repository. 

H2 is being used as default database is working in 'file' mode and can't handle too many promptsCurrently, OpenAI's 'evals' repository contains 300k+ prompts.

To configure Mysql you need to set the following OS environment variables
- MHBP_DB_URL
- MHBP_DB_USERNAME
- MHBP_DB_PASSWORD

db url for default installation of Mysql is:

```text
jdbc:mysql://localhost:3306/mhbp?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=CONVERT_TO_NULL&autoReconnect=true&failOverReadOnly=false&maxReconnects=10&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=America/Los_Angeles&sslMode=DISABLED&allowPublicKeyRetrieval=true
```
where:
- localhost - address on which mysql is listening
- 3306 - port (default value for mysql)
- mhbp - name of scheme to use 

> - For mysql Connect/J 5.7 the value zeroDateTimeBehavior must be zeroDateTimeBehavior=convertToNull
> - for version 8.x correct value is zeroDateTimeBehavior=CONVERT_TO_NULL


To use mysql as a target database profile must be specified in command line:

```text
java -Dprofile=mysql -jar target/mhbp.jar
```


