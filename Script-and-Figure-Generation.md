We should include a detailed set of instructions for:
1. Generating *all* figures that we might use in a paper.
2. Reading and understanding exactly what is generated, including what data is used.

For example, right now I would have trouble reading the various chappie csv files. This is the place to detail what each file entails. It'll avoid confusion, force us to have a discussion about what we are tracking, and help us generate some new figures using the existing data if we are rapidly prototyping stuff for a paper.

Please detail the data files below (including an example or two) and the chappie plots that we have been using (again with an example or two). Then please show how to generate the plots from the data files. Let us know how to re-use the script for new benchmarks as well.

## Chappie data files

The chappie produces two data files after execution: chappie.trace.csv and chappie.thread.csv. The files are an archive of the program state at each chappie timestamp.

### Timestamp

A chappie timestamp is the amount of time chappie believes it has run since program start. The timestamp is the polling rate times the number of measurements but does not take into account the measurement overhead. The overhead has been observed to be small for native Java measurements (Thread.State, MXBean) and large for JNA measurements (jRAPL, Thread Core).

### Trace

chappie.trace.csv is a long format data frame of the number of threads per state for each chappie timestamp; e.g.

|time|count|state   |
|----|-----|--------|
| 0  |  4  |active  |
| 0  |  3  |inactive|

### Thread

chappie.thread.csv is a long format data frame describing the chappie thread state for each thread and timestamp. The chappie thread state is made up of the following information:

- The core that the thread is executing on
- The differential package energy consumption (CPU + cache) in joules
- The differential DRAM energy consumption in joules
- The differential memory allocation in bytes

The data frame layout is

|time|thread|core|package|dram|bytes|
|-|-|-|-|-|-|
|0|Chaperone|11|0.012|0.0009|1300000

## Chappie plots

## Generating plots from data files
