In order to run chappie, your system must have GLIBC to provide access to the core measurements.

chappie uses a Java Agent to inject a method for core mapping into Runnable.run. The agent is included in chappie.jar, so the path used for chappie is sufficient.

chappie bootstraps the main method of another Java program using the [URLClassLoader](https://docs.oracle.com/javase/8/docs/api/java/net/URLClassLoader.html). This is required so that the invoked program is in the same process as chappie. The invocation is effectively identical to regular java execution.

Consider executing chappie_test, a microbenchmark we use for testing. Normally, it is invoked with

```bash
export $JARS="/home/timur/Projects/chappie/test/chappie_test.jar"

java -cp $JARS chappie_test.Benchmark 1
```

to run a single matrix multiplication thread. To bootstrap this with chappie, we need to provide a url link to the jar as well as the same execution parameters

```bash
export CHAPPIE_PATH="/home/timur/Projects/chappie/chappie.jar"
export JARS="$CHAPPIE_PATH:/home/timur/Projects/chappie/test/chappie_test.jar"

jar_url=file://home/timur/Projects/chappie/test/chappie_test.jar

java -cp $JARS -javaagent:$CHAPPIE_PATH chappie.Chaperone $jar_url chappie_test.Benchmark 1
```

This will execute the matrix multiplication program while also observing the runtime.

An example directory is provided along with a template at `chappie/test/run/` to assist in benchmark creation.

# The info below here is deprecated and needs to be updated once we have settled into the new framework

## chappiebench

### Building
chappiebench is built by executing

```bash
$ ant jar
```

at `/chappiebench/chappiebench`.

### Running
chappiebench is run by executing

```bash
$ sudo ./run.sh
```

at `/chappiebench/chappiebench/run`.

## dacapo

### Building
dacapo requires `dacapo-9.12-bach.jar` at `/chappiebench/dacapo`. It can be obtained from `/home/timur/Projects/chappiebench/dacapo/` or through.

Once the `.jar` has been acquired, dacapo is built by executing

```bash
$ ant jar
```
at `/chappiebench/dacapo`.

### Running
dacapo is run by executing'

```bash
$ sudo ./run.sh
```

at `/chappiebench/dacapo/run`.

## GraphChi

The project is currently present in my home directory path:
`/home/rsaxena3/work/graphchi-java`

### Building
GraphChi's jar is built with

```bash
$ mvn clean compile install assembly:single
```

the resultant jar will be placed in `/graphchi/target/`.

### Running
pagerank is run with:

```bash
$ shards=<number of shards you want to use for graphchi, up to 20>
$ export CHAPPIE_PATH=/home/your user name/path/to/chappie.jar
$ sudo java -Xmx2048m -cp target/graphchi-java-0.2.2-jar-with-dependencies.jar:$CHAPPIE_PATH edu.cmu.graphchi.apps.PagerankChappie twitter/twitter-2010.txt shards edgelist
```