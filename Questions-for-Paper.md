The following is a list of questions that I (Anthony) have for writing the paper. I know some of the answers, but the details are likely not 100% correct. I also recognize some of these questions have pages in the wiki. That is fine, please link to those pages. In essence, if you feel the information on a wiki page is inadequate, please provide information.

For Timur:
  1. How are Java threads paired with system threads?
  2. What threads can't we pair with? 
  3. What sampling rates are we using?
  5. How are we binning threads? Is it call site?

  - (TODO) Please make a pass at the chappie algorithm specification.
    - Algorithm #1: Attribution of energy
  - (TODO) Please make a pass at the chappie programmable API code sample 

For Khaled:
  1. What is the difference between java threads, java system threads, and java daemon threads?   
  
Any thread created by the application is considered User Thread (Normal Thread). Java System Threads are threads created by the Java Virtual Machine for specific tasks such as Garbage Collection or Signal Handlers.
<br/>
Daemon threads VS Non-Daemon Threads : There is one important <b>Technical Difference</b>. The java application will not be considered as complete until all <b>Non-Daemon</b> threads are complete. Most of the Java System Threads run as Daemon threads. Another important difference is that they get low priority in terms of scheduling.

You can create a while(true) thread and mark it as a Daemon. Once your application completes, JVM will terminate this daemon thread.


  2. What have we instrumented with javasist?
     <ul>
      <li>System.exit : Adding if(true) return to prevent benchmarks from calling this method</li>
      <li>For OS Stats: Instrumenting All Long Methods to insert profiling Callbacks at the beginning and end of each method</li>
       <li> Profiling Thread Class to record Call Site (Timor Can elaborate more on that) </li>
       <li> Instrumenting all runnable classes  run method -- (Timor Can elaborate more on that) </li>
      </ul?


  3. What version of javasist, java VM, OLTPBench, dacapo etc are we using?
  4. How are we validating ground truth? System-level attribution?

For Rachit:
  - Required graphs:
    - Physical distribution of energy
      - x-axis: timestamp
      - y-axis: energy
      - stacked bars consisting of cpu #1, cpu #2, dram #1, dram #2
    - Application vs system distirubition of energy
      - x-axis: timestamp
      - y-axis: energy
      - stacked bars consisting of energy attributed to application threads, energy attributed to system threads
    - Thread distrubition of energy
      - x-axis: timestamp
      - y-axis: energy
      - stacked bars consisting of energy attributed to each application threads at each timestamp
    - Total core distrubition of energy
      - x-axis: thread
      - y-axis: energy
      - stacked bars consisting of energy attributed to each application threads for total consumption (the one
        we worked on together)
        
