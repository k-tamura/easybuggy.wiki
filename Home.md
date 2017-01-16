## To develop on eclipse:

```bash
mvn eclipse:eclipse
```

## To attach a remote debugger:

* Connection type: Standard (Socket Listen)
* Host: localhost
* Port: 9009

## Issues which can be reproduced by EasyBuggy now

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

  * ExceptionInInitializerError / NoClassDefFoundError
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
