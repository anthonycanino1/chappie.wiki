<h3>Generate Energy/Bytes for All Benchmarks</h3>
<h4><u>generate_reports.sh</u></h4>

It iterates overall iterations of  each benchmark and generates a graph for the relation of total bytes and energy and as a pdf.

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