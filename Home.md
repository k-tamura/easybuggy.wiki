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
  * Truncation Error
  * Loss of Trailing Digits

## To develop on eclipse:

```bash
mvn eclipse:eclipse
```

## To build war and runnable jar:

```bash
mvn package
```

## To start by mvn command (w/ embedded Jettty):

```bash
mvn clean install exec:exec
```

## To start by runnable jar (w/ Payara micro):

```bash
java -jar easybuggy.jar
```

w/ JVM options:
```
-Xmx256m -XX:MaxPermSize=64m -XX:MaxDirectMemorySize=90m -XX:+UseSerialGC -Xloggc:logs/gc.log -XX:+PrintHeapAtGC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=10M -XX:GCTimeLimit=15 -XX:GCHeapFreeLimit=50 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/ -XX:ErrorFile=logs/hs_err_pid%p.log -XX:NativeMemoryTracking=summary -agentlib:jdwp=transport=dt_socket,server=y,address=9009,suspend=n -Dderby.stream.error.file=logs/derby.log -Dderby.infolog.append=true -Dderby.language.logStatementText=true -Dderby.locks.deadlockTrace=true -Dderby.locks.monitor=true -Dderby.storage.rowLocking=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=7900 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false
```

## To start by another container, for example Tomcat:

```bash
cp ROOT.war ${CATALINA_HOME}/webapps/
${CATALINA_HOME}/bin/startup.sh
```

## To attach a remote debugger:

* Connection type: Standard (Socket Listen)
* Host: localhost
* Port: 9009

## Trouble shooting

EasyBuggy may not work correctly on Windows.

* If you get the following error,
```
[2017-02-10T10:51:12.058+0900] [Payara Micro 4.1] [WARNING] [] [javax.enterprise.web] [tid: _ThreadID=15 _ThreadName=http-thread-pool(3)] [timeMillis: 1486691472058] [levelValue: 900] [[
  StandardWrapperValve[org.t246osslab.easybuggy.MainServlet]: Servlet.service() for servlet org.t246osslab.easybuggy.MainServlet threw exception
org.apache.jasper.JasperException: PWC6345: There is an error in invoking javac.  A full JDK (not just JRE) is required
        at org.apache.jasper.compiler.DefaultErrorHandler.jspError(DefaultErrorHandler.java:92)
        at org.apache.jasper.compiler.ErrorDispatcher.dispatch(ErrorDispatcher.java:378)
        at org.apache.jasper.compiler.ErrorDispatcher.jspError(ErrorDispatcher.java:119)
        at org.apache.jasper.compiler.Jsr199JavaCompiler.compile(Jsr199JavaCompiler.java:208)
        at org.apache.jasper.compiler.Compiler.generateClass(Compiler.java:384)
        ...
```

then you may have to add JDK/bin to path and run JRE/bin/java.

```
set path=%path%;C:\Program Files\Java\jdk1.8.0_121\bin
"C:\Program Files\Java\jdk1.8.0_121\jre\bin\java" -jar easybuggy.jar
```

* If you get the following error,

```
[INFO] --- exec-maven-plugin:1.2:exec (startup-embedded-jetty) @ easybuggy ---
Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=32m; support was removed in 8.0
ERROR: transport error 202: bind failed: Address already in use
ERROR: JDWP Transport dt_socket failed to initialize, TRANSPORT_INIT(510)
JDWP exit error AGENT_ERROR_TRANSPORT_INIT(197): No transports initialized [debugInit.c:750]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 2.715 s
[INFO] Finished at: 2017-02-10T11:19:47+09:00
[INFO] Final Memory: 12M/226M
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.codehaus.mojo:exec-maven-plugin:1.2:exec (startup-embedded-jetty) on project easybuggy: Command execution failed. Process exited with an error: 2(Exit value: 2) -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
```

then you should kill a java process (using task manager).