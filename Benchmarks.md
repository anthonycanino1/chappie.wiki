The following is a list of benchmarks that we are using for chappie.

* chappiebench
* dacapo
* graphchi

For each benchmark, please include a few notes about installing and running. We don't have to rewrite the installation instructions for the benchmarks; instead, just jot down a few things that might be helpful if someone familiar with chappie but unfamiliar with the specific benchmark needs to run.

## chappiebench

## dacapo

## pagerank

## GraphChi:
The project is currently present in my home directory path:
</home/rsaxena3/work/graphchi-java>

* To compile and create jar with dependencies:
**> mvn clean compile install assembly:single**
The above line will create a dependency jar in target/ folder

* To run Pagerank with chappie:
**> sudo java -Xmx2048m -cp target/graphchi-java-0.2.2-jar-with-dependencies.jar:/home/rsaxena3/work/chappie/chappie.jar edu.cmu.graphchi.apps.PagerankChappie twitter/twitter-2010.txt 1 edgelist**

* The number '1' (second last parameter) represents number of shards, and is configurable up-to 20 shards

As per new chappie implementation I've commented **Chaperone.chaperone.dismiss()** 