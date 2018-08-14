<h3>Chappie Method-Stats Integration</h3>

The run.sh has been modified to accept additional two parameters. One is a classpath entry that points to the method_stats.jar and the other is related to adding a new java agent.
<p>
The code that will invoke run.sh wiht OS stats will look like this:
sudo /home/kmahmou1/chappie_project/chappie/run/run.sh target/graphchi-java-0.2.2-jar-with-dependencies.jar "" edu.cmu.graphchi.apps.Pagerank "twitter/halftwitter.txt 1 edgelist" -javaagent:/home/kmahmou1/chappie_project/chappie/vendor/method_stats.jar="profile,1,long_method_graphchi,chappie.util.StatsUtil.notify_before,chappie.util.StatsUtil.notify_after" ":/kmahmou1/chappie_project/chappie/vendor/method_stats.jar"
</p>
<br/>
Here, the additional parameters are:
<br/>
<br/>

First Parameters
-javaagent:/home/kmahmou1/chappie_project/chappie/vendor/method_stats.jar="profile,1,long_method_graphchi,chappie.util.StatsUtil.notify_before,chappie.util.StatsUtil.notify_after"
<br/>
<br/>
Second Parameter:
":/kmahmou1/chappie_project/chappie/vendor/method_stats.jar"


<b>Important Note:</b> Make sure to change the CHAPPIE_PATH variable in your run.sh to point to your chappie installation. 
<br/>
<br/>
<b>Important Note:<b/> Make sure you also do "ant jar" when you pull chappie.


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

<h3>Profile Mode</h3>
profile mode output file name is method_stats.csv and will be created in the current directory.