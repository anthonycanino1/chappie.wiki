This page describes our solution to the problem of retrieving the executing core of a thread in a Java runtime. While there a couple of ways to retrieve the core location of a thread in linux, most of these are very slow. Therefore, we directly read the core from `/proc/pid/task/tid/stat'. This file is a space delimited record of a thread's details. In particular, the 38th entry is the current core. Therefore, we need to be able to dynamically locate, read and parse this file to measure the core.

### Locating `/stat`

First, we need to design a method to find `/stat` in the Java runtime. Unfortunately, Java does not expose the user to the underlying operating system, so pure Java cannot retrieve the linux pid or tid. Luckily, we can use [Java Native Access](https://github.com/java-native-access/jna) to make calls to C libraries. In this case, we import GLIBC, which exposes [syscall](http://man7.org/linux/man-pages/man2/syscall.2.html). The [syscall table](https://filippo.io/linux-syscall-table/) shows that we need syscall 39 for getpid and 186 for gettid.

Unfortunately, this only solves half our problem; getpid can reliably be used to get the parent directory. However, gettid returns the tid of calling thread. Therefore, we need to force a thread call gettid without modifying the source code.

### Thread modification at runtime

Our current solution uses [javassist](http://jboss-javassist.github.io/javassist) to inject a method before Runnable.run using a premain Agent to modify the class before main. To guarantee that each object is properly modified, we recursively crawl up the object's class hierarchy to determine if it implements the [Runnable](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) interface.

The injected method maps the Thread name to the result of gettid, which is invoked by the calling thread as a result of the modification. As a result, an external library can provide a Thread's name to retrieve its tid. We abstract away most of this work into a single [getCore()](https://github.com/anthonycanino1/chappie/blob/master/src/chappie/util/GLIBC.java#L52) method that requires only the Thread name. getCore() reads in the file, extracts the 38th element and parses it into an int.

As a result, chappie can call getCore(pid, name) during its polling to get the core of a thread. Certain system threads cannot be mapped, so chappie provides a default -1 to indicate this.