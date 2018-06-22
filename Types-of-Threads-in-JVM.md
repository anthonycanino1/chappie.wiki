<h3>Daemon Threads</h3>

A Daemon thread is a low priority thread running in the background. JVM terminates and considers program as completed if all current running threads are Daemon threads.

To mark any thread as a Daemon Thread : java.lng.Thread#setDeamon

Below are some of the JVM Threads
Reference : <a href="http://blog.jamesdbloom.com/JVMInternals.html#threads">RVM Threads</a>

<h4>Period Task Threads</h4>
These threads perform jobs periodically. Example of such threads is the TimerThread in JikesRVM. The TimerThread can ask individual threads for example to read performance counter values as soon as they take the next yield point.
These threads have the following structure

<code>
run() {
    while(true) {
   
         sleep(some_period);
         //After waking up
         //Do some work
         //Here I am citing an example of how the timer Thread in JikesRVM as threads to read performance counters
         for each (Thread thr in AllThreads) {
              //Note here that the timer thread does not read counters. It just modifies data inside each thread so that it knows it should read performance counters.
              if(performance_monitoring_enabled) thr.read_counters=true
         }
    }
}
</code>

<h4>Signal Dispatcher/Handler</h4>
Signals such as SIGKILL are handles by the Signal Dispatches / Handler thread.

<h4>Garbage Collection Threads</h4>
Depending on the JVM implementation, there could be more than one Garbage Collection thread.  Before performing garage collection, all other thread much reach a safe executing point and mush yield.

The timer thread mentioned earlier might do some coordination between various background threads.

