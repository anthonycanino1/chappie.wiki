<h3>Chappie Report Generator Tool:</h3>
A python script that generates csv reports from "chappie.thread.data.csv" by executing direct sql statements. The following functionalities are supported:
<br/>
<br/>
<ul>
    <li>Loading "chappie.thread.data.csv" file into the database. More than one file can be loaded </li>
    <li>Executing queries on the database and exporting the query result as csv</li>
</ul>

<h3>Database/Tables:</h3>

There is only one table that has the same structure as the "chappie.thread.data.csv" with one addition column that stores the benchmark name. Hence, data for more than one benchmark can be stored.
<div align="center">
<table>
<tr><td colspan="2" align="center">chappie_thread_data</td></tr>
<tr><td>Column Name</td><td>Type</td></tr>
<tr><td>benchmark_name</td><td>string</td></tr>
<tr><td>thread_name</td><td>string</td></tr>
<tr><td>dram</td><td>Decimal</td></tr>
<tr><td>pkg</td><td>Decimal</td></tr>
<tr><td>time</td><td>Integer</td></tr>
<tr><td>bytes</td><td>Integer</td></tr>
<tr><td>core</td><td>Integer</td></tr>
</table>
</div>

<h3>Script Parameters and Environment</h3>
The script file name is <b>analyze.py</b> and it requires a file <b>kutils.py</b> that is included in the same repository.
The script has following parameters:

<ul>
    <li>mode: Are we running to insert data or to query data ? Values: <b>insert</b> or <b>report</b></li>
    <li>input: The path to the csv file that contains chappie thread data. Example: <b>sunflow_large_thread.csv</b>. Use this parameter only if you are inserting data into the database.</li>
    <li>benchmark: A name you give to the benchmark. This parameter should always be supplied. After inserting the data, you should supply the same name you used during insertion</li>
    <li>sql_file: The path of to the sql file that contains queries and query names. Use this only if you are using the report mode. For each query, a cs file will be generated and the name will reflect the benchmark and the query name</li>
</ul>

<h3>Order of columns in chappie.thread.data.csv</h3>
The order of columns in chappie.thread.data.csv should be : time,thread_name,bytes,dram energy,pkg energ ,core

<h3>Inserting Data</h3>
Example:
<code>python analyze.py -mode insert -input chappie.thread.data.csv -benchmark test1</code>

<h3>Querying and extracting data</h3>
Example: <code>python analyze.py -mode report -sql_file default.sql -benchmark test1</code>

<h3>Structure of the SQL File</h3>
The structure of the sql is as follows
<ul>
<li>line 1 contains the query name</li>
<li>the following line contains the query</li>
<li>you can put as many queries as you want as long as you follow the above convention. For example, line 3 contains query name, line 4 contains the query if we already have the first query set.</li>
<li>Do not split the query into multiple lines. The parser parses line by line to distinguish the name from the query</li>
</ul>

Below is an example sql file content:
<br/>
<div style="background-color:grey">
byte_energy<br/>
SELECT time,SUM(dram),SUM(pkg),SUM(bytes) FROM chappie_thread_data where benchmark_name = ? GROUP BY benchmark_name,time ORDER BY TIME ASC <br/>
byte_energy_per_thread<br/>
SELECT time,thread_name,SUM(dram),SUM(pkg),SUM(bytes) FROM chappie_thread_data where benchmark_name = ? GROUP BY benchmark_name,time, thread_name ORDER BY thread_name,TIME ASC
</div>

<h3>CSV Generated Files</h3>
Given than the sql_file contains one query named "q1" and the benchmark name is "test_bench", one csv file will be generated with the name <b>"report_test1_bennch_q1.csv"</b>. The file is <b>"report_${benchmark_name}_${query_name}.csv"</b>

<h3>Final Comments on queries</h3>
You can write any queries you want. However, there the following "where clause parameter" is mandatory and should be the only one : <code>where benchmark_name = ?</code>
<br/>
With sql, generating reports is much simpler with less time. For example, we can merge intervals in SQL by using inner queries and group-by.

<h3>Resetting Database and Removing Everything</h3>
The script generates a file <b>"chappo.db"</b>. If you want to delete everything and start again, just delete this file.

<h3>Other Utilities</h3>
<h4><u>split_by_col.py</u></h4>
Splits a csv file into multiple files by a certain column index. For example, if we want to draw energy consumption for threads over time in one graph using gnuplot, we need to separate thread logs.

Example Usage: <code>python split_by_col.py -input input.csv -col 1</code>
<br/>
<br/>
<b>Note:</b>The <b>col</b> parameter is <b>zero</b> indexed. In the previous example, we are splitting based on the second column.

<h4><u>remove_liers.py</u></h4>
A tool that removes outliers from a csv file.<br/>
It received two parameters: input and col. <br/>
Exmaple : <code>python remove_liers.py -input chappie.thread.data.csv -col 3</code> <br/>
The output file name for the above example is "chappie.thread.data_no_outliers.csv"

<h4><u>bench_stats.py</u></h4>

<h3>Resetting Database and Removing Everything</h3>