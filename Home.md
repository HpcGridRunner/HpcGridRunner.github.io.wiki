# HPC GridRunner

HPC GridRunner is a simple command-line interface to high throughput computing using a variety of different grid computing platforms, including **LSF, SGE, SLURM**, and **PBS**. You simply create a file containing the many unix commands that you want to have executed, where each command had no dependencies on any other command, and HPC GridRunner will batch and launch the commands for execution on your compute farm. The execution status (success, failure) is tracked for each command, so that if any individual command should fail, it will be flagged and identified to the user for further investigation.

HPC GridRunner includes generic support for Bioinformatics applications, where the user would like to run some bioinformatics application on each sequence included in a large multi-fasta file, such as a **blast search** or a **hmmer Pfam search**. HPC GridRunner facilitates this by batching sequences to your liking and executing each **blast **or **pfam **search in parallel.

## Questions, comments, etc?

Please use the google group:  [https://groups.google.com/forum/#!forum/hpcgridrunner](https://groups.google.com/forum/#!forum/hpcgridrunner)