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
java -jar easybuggy.jar -Dspring.mail.host=192.168.1.2 -Dspring.mail.port=9925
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

## [Extra] To develop quickly on terminal:

```bash
git clone https://github.com/k-tamura/easybuggy
cd easybuggy
cp src/main/java/org/t246osslab/easybuggy/TestServlet.java src/main/java/org/t246osslab/easybuggy/exceptions/NewServlet.java
grep -l "Test" src/main/java/org/t246osslab/easybuggy/exceptions/NewServlet.java | xargs perl -i -pe "s/Test/New/g"
grep -l "test" src/main/java/org/t246osslab/easybuggy/exceptions/NewServlet.java | xargs perl -i -pe "s/test/new/g"
vi src/main/java/org/t246osslab/easybuggy/exceptions/NewServlet.java
mvn clean install
curl http://localhost:8080/new
```
