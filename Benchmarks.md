# chappie

The current chaperone uses a modified jdk that instantiates the chaperone during start up. For execution on our system at Binghamton University, you will have to add the following to your bash shell before doing anything else:

```bash
export JAVA_HOME=/home/timur/Research/jdk9/build/linux-x86_64-normal-server-release/jdk
export PATH=$JAVA_HOME/bin:$PATH
```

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