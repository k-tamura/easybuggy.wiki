## To develop on eclipse:

```bash
mvn dependency:sources
mvn eclipse:eclipse
```

## To build war and runnable jar:

```bash
mvn package
```

## To startup by mvn command:

```bash
mvn clean install
```

## To startup runnable jar:

```bash
java -jar easybuggy.jar
```

w/ JVM options:
```
-Xmx256m -XX:MaxPermSize=64m -XX:MaxDirectMemorySize=90m -XX:+UseSerialGC -Xloggc:logs/gc.log -XX:+PrintHeapAtGC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=10M -XX:GCTimeLimit=15 -XX:GCHeapFreeLimit=50 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/ -XX:ErrorFile=logs/hs_err_pid%p.log -XX:NativeMemoryTracking=summary -agentlib:jdwp=transport=dt_socket,server=y,address=9009,suspend=n -Dderby.stream.error.file=logs/derby.log -Dderby.infolog.append=true -Dderby.language.logStatementText=true -Dderby.locks.deadlockTrace=true -Dderby.locks.monitor=true -Dderby.storage.rowLocking=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=7900 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false
```

## To change port:

```bash
java -jar easybuggy.jar -httpPort=7777
```

## To overwrite application properties:

```bash
java -jar -Dmail.smtp.host=192.168.1.2 -Dmail.smtp.port=9925 easybuggy.jar
```

## To start on another container, for example Tomcat:

```bash
cp ROOT.war ${CATALINA_HOME}/webapps/
${CATALINA_HOME}/bin/startup.sh
```

## To stop:

Click <kbd>Ctrl</kbd>+<kbd>C</kbd> or access to `http://localhost:8080/exit`

## To attach a remote debugger:

* Connection type: Standard (Socket Listen)
* Host: localhost
* Port: 9009

***