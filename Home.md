## To develop on eclipse:

```bash
mvn eclipse:eclipse
```

## To attach a remote debugger:

* Connection type: Standard (Socket Listen)
* Host: localhost
* Port: 9009

## EasyBuggy can reproduce:

 * Troubles

  * Memory Leak (Java heap space)
  * Memory Leak (PermGen space)
  * Memory Leak (C heap space)
  * Dead Lock (Java)
  * Dead Lock (SQL)
  * Endless Waiting Process
  * Infinite Loop
  * Redirect Loop
  * JVM Crash (EXCEPTION_ACCESS_VIOLATION) 
  * Network Socket Leak
  * Database Connection Leak
  * File Descriptor Leak 

 * Vulnerabilities

  * XSS
  * SQL Injection

 * Errors

  * ExceptionInInitializerError
  * NoClassDefFoundError
  * OutOfMemoryError (Java heap space) 
  * OutOfMemoryError (Requested array size exceeds VM limit)
  * OutOfMemoryError (unable to create new native thread)
  * OutOfMemoryError (GC overhead limit exceeded)
  * OutOfMemoryError (PermGen space)
  * OutOfMemoryError (Direct buffer memory)
  * StackOverflowError
  * UnsatisfiedLinkError

 * Others

  * Integer Overflow
  * Round Off Error
  * Loss of Trailing Digits

## Quck start by runnable war:

```bash
wget https://github.com/k-tamura/easybuggy/releases/download/0.1.1/easybuggy.jar
java -Xmx256m -XX:MaxPermSize=32m -XX:MaxDirectMemorySize=90m -XX:+UseSerialGC -Xloggc:logs/gc.log -XX:+PrintHeapAtGC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=10M -XX:GCTimeLimit=15 -XX:GCHeapFreeLimit=50 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/ -XX:ErrorFile=logs/hs_err_pid%p.log -XX:NativeMemoryTracking=summary -XX:+UnlockCommercialFeatures -XX:+FlightRecorder -agentlib:jdwp=transport=dt_socket,server=y,address=9009,suspend=n -Dderby.stream.error.file=logs/derby.log -Dderby.infolog.append=true -Dderby.language.logStatementText=true -Dderby.locks.deadlockTrace=true -Dderby.locks.monitor=true -Dderby.storage.rowLocking=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=7900 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -jar easybuggy.jar 
```