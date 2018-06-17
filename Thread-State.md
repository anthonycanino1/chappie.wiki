chappie's thread state is a set of runtime observations used to roughly characterize a thread. The thread statement is composed of activity, executing core, energy consumed, and memory allocated marked with the Thread's identity and a timestamp.

### Identity
Thread identity is the observed thread's name.

### Timestamp
chappie *currently* uses an internal counter to mark each observation temporally. The timestamp for a particular observation is the counter times the polling rate.

### Activity
Thread activity is estimated from Java [Thread.State](https://docs.oracle.com/javase/8/docs/api/index.html?java/lang/Thread.State.html) by assuming that only threads in the runnable state are active. All other states are considered inactive.

### Core
While the current executing core value is relatively simple, the process of retrieving it is not. For a full description of our solution to this problem, please refer to [Core Measurement](https://github.com/anthonycanino1/chappie/wiki/Core-Measurement).

### Energy
chappie uses [jRAPL](http://kliu20.github.io/jRAPL) to make instantaneous measurements. Observations are differential, i.e., the amount of energy consumed since the last timestamp. This is estimated using the following given a timestamp:

1) The measured energy can be subtracted from the measured energy of the previous timestamp to get the differential energy at the timestamp
2) Only threads in the active state consumed energy. Therefore, the differential energy can be divided by the number of active threads to attribute energy consumption to each active thread. Inactive threads are assigned 0 energy.

### Memory
chappie uses [ThreadMXBean](https://docs.oracle.com/javase/8/docs/jre/api/management/extension/com/sun/management/ThreadMXBean.html) to track the memory allocation of a thread during runtime. There are some small caveats to setting up com.sun.management.ThreadMXBean, but they are easily handled.

### State Record

The following is an example of a chappie thread state

|time|thread|core|package|dram|bytes|
|-|-|-|-|-|-|
|0|Chaperone|11|0.012|0.0009|1300000
