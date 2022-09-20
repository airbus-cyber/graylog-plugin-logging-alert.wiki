If the central maven publication fails, it is always possible to publish jars in the local repository cache.

```
mvn install:install-file -Dfile=target/graylog-plugin-logging-alert-4.0.0.jar -DgroupId=com.airbus-cyber-security.graylog -DartifactId=graylog-plugin-logging-alert -Dversion=4.0.0 -Dpackaging=jar -DgeneratePom=true -DcreateChecksum=true
mvn install:install-file -Dfile=target/graylog-plugin-correlation-count-4.0.0.jar -DgroupId=com.airbus-cyber-security.graylog -DartifactId=graylog-plugin-correlation-count -Dversion=4.0.0 -Dpackaging=jar -DgeneratePom=true -DcreateChecksum=true
```