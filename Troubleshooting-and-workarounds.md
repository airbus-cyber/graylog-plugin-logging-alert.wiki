Release build failure
If the deploy phase of a release build failed and the jar is not present on maven central, it may still recover after a few hours. Check the presence of the jar both on maven central and nexus:
* https://central.sonatype.com/artifact/com.airbus-cyber-security.graylog/graylog-plugin-correlation-count
* https://repo1.maven.org/maven2/com/airbus-cyber-security/graylog/graylog-plugin-correlation-count/
* https://oss.sonatype.org/#nexus-search;quick~graylog-plugin-correlation-count

If the maven central publication completely fails, it is always possible to publish jars in the local repository cache. But that's a workaround to achieve local builds only.
```
mvn install:install-file -Dfile=target/graylog-plugin-logging-alert-4.0.0.jar -DgroupId=com.airbus-cyber-security.graylog -DartifactId=graylog-plugin-logging-alert -Dversion=4.0.0 -Dpackaging=jar -DgeneratePom=true -DcreateChecksum=true
mvn install:install-file -Dfile=target/graylog-plugin-correlation-count-4.0.0.jar -DgroupId=com.airbus-cyber-security.graylog -DartifactId=graylog-plugin-correlation-count -Dversion=4.0.0 -Dpackaging=jar -DgeneratePom=true -DcreateChecksum=true
```