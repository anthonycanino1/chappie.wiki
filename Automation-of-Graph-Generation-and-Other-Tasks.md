<h3>Generate Graph for All Benchmarks</h3>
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
 