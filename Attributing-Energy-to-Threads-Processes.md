<h2>Related Work</h2>


<h3> 
<a target="_blank" href="https://patents.google.com/patent/US8015566B2/en">Attributing energy consumption to individual code threads in a data processing system</a>
</h3>
Execution times of individual threads is a substantial part of their attribution as in Chappie. They execute both or portions of different threads in one measurement interval and they assign energy to threads based on their execution time.

<h3><a href="https://www.usenix.org/system/files/conference/atc17/atc17-smejkal.pdf">E-Team: Practical Energy Accounting   for Multi-Core Systems</a></h3>

Attributes energy to whole applications instead of threads. They modify or implement a new Operating Systems Scheduler called Team-Scheduler. They schedule threads that belong to the same application/process on the same package/CPU. Any utilized cores get assigned idle threads. This way, the eliminate intervention from other applications.

In order to use e-team we have to download their modified OS version TUD-OS and the e-team library. The e-team library depends on their OS modifications.

<a href="https://github.com/TUD-OS/eteam">TUD-OS e-team version</a>
<br/>
<a href="https://github.com/TUD-OS/eteam-rt">e-team library</a>.

