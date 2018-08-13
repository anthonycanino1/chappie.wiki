<h3>Thread Stats CSV File Format</h3>

Below is the format of each line:

${thread_name},${method_name},${event_name},${timestamp},${epcoh},${dram_socket1},${uncore_socket1},${pkg_socket1},,${dram_socket2},${uncore_socket2},${pkg_socket2},${thread1_name},${thread1_userjiffies},${thread1_osjiffies},${thread1_coremapping},${thread2_name},${thread2_usersjiffies},${thread2_osjiffies},${thread3_coremapping}

Below is the contents of each line

<ol>
<li>Thread Name</li>
<li>Method Name</li>
<li>Event Name: Either Start or END</li>
<li>Timestamp: In Milliseconds</li>
<li>Energy Epoch: This field will always be read</li>
<li>DRAM for first package</li>
<li>Uncore for first package</li>
<li>Pacakge for first package</li>
<li>DRAM for second package</li>
<li>Uncore for second package</li>
<li>Pacakge for second package</li>
<li>Number of Jiffies. This indicates the number of OS sample records. An OS sample record includes name of the thread and jiffies readings and core id as described below.</li>
<li>
Jiffies Reading:These are also fields of a csv but their length might depend on number of threads
<ol>
   <li>thread_name</li>
   <li>os_jiffies</li>
   <li>user_jiffies</li>
   <li>core_id</li>
</ol>
</li>
</ol>
