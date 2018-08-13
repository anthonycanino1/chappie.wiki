<h3>Thread Stats CSV File Format</h3>

Below is the format of each line:

${thread_name},${method_name},${event_name},${timestamp},${epcoh},${dram_socket1},${uncore_socket1},${pkg_socket1},,${dram_socket2},${uncore_socket2},${pkg_socket2},${thread1_name},${thread1_userjiffies},${thread1_osjiffies},${thread1_coremapping},${thread2_name},${thread2_usersjiffies},${thread2_osjiffies},${thread3_coremapping}

Notes:
<ul>
<li>${event_name} is either START or END</li>
<li>timestamp in milliseconds</li>
<li>${epoch} Only related to the OSSAMPLE and VMSAMPLE modes. It will always be there. You can ignore when processing or parsing</li>
</ul>