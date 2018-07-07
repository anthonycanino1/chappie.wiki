<h3>Generate Energy/Bytes for All Benchmarks</h3>
<h4><u>generate_reports.sh</u></h4>

It iterates overall iterations of  each benchmark and generates a graph for the relation between total bytes and energy and produces a pdf file.

The folder structure should be:

<ul>
<li>Top-Level Folder Tool:
<ul>
<li>
gnu plot files (plt files)
</li>
<li>
Python Scripts Related to Chappie Report Generator: analyze.py, kutils.py, sql files
</li>
<li>Remove Outliers Script: remove_liers.py</li>
<li>Benchmark Stats Script: bench_stats.py</li>
<li>Automation Scrit: generate_report.sh  Runs across all iterations of a benchmark and generates one report for each iteration</li>

<li>benchmarks (folder)</li>
<ul>
<li>sunfow (fiolder)</li>
<ul>
<li>iteration_1(folder that contains the csv file include chappie.thread.data.csv)</li>
<li>iteration_name_does_not_matter (Same as above)</li>
<li>...etc .. More iterations</li>
</ul>
<li>..etc More benchmarks</li>
</ul>
</ul>
</li>
</u>
 
<h4><u>Output of generate_reports.sh</u></h4>
For each benchmark iteration a report will be generated in "reports/${benchmark_name}/${iteration_name}

<h3>Adding Other Graphs</h3>
You will need to

<ul>
<li>Create a gnuplot file for that graph</li>
<li>Modify the generate_report.sh: Code will be similar to the energy/bytes in the shell file
<ul>
<li>Add code to call the relevant plot file</li>
<li>Copy the plot new pdf file to the folder</li>
<li>A new query will be added to the query file</li>
</ul>
</li>
<li>Some code might be written to generate a plot file if needed. If the plot need to have multiple lines per thread</li>
</ul>

<h3>Other Utilities</h3>
<h4><u>split_by_col.py</u></h4>
Splits a csv file into multiple files by a certain column index. For example, if we want to draw energy consumption for threads over time in one graph using gnuplot, we need to separate thread logs.

Example Usage: <code>python split_by_col.py -input input.csv -col 1</code>
<br/>
<br/>
<b>Note:</b>The <b>col</b> parameter is <b>zero</b> indexed. In the previous example, we are splitting based on the second column.
<br/>
Example: Separate records in chappie.threads.data.csv into multiple files based on <b>thread name</b>

<h4><u>remove_liers.py</u></h4>
A tool that removes outliers from a csv file.<br/>
It received two parameters: input and col. <br/>
Exmaple : <code>python remove_liers.py -input chappie.thread.data.csv -col 3</code> <br/>
The output file name for the above example is "chappie.thread.data_no_outliers.csv"

<h4><u>bench_stats.py</u></h4>
For each iteration of a benchmark, this tool generates a csv file containing the following info
<ul>
<li>Iteration Name</li>
<li>Avg of DRAM Energy</li>
<li>Std of DRAM Energy</li>
<li>Avg of PKG Energy</li>
<li>Std of PKG Energy</li>
<li>Avg of (DRAM + PKG)</li>
<li>Std of (DRAM + PKG)</li>
</ul>
<br/>
<br/>
Example invocation: <code>python bench_stats.py -benchmark sunflow</code>

<b>Important/Folder Structure</b> Folder structure must be as described in the automation section