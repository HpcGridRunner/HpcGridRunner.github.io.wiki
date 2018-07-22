## Installing HPC GridRunner

Download HPC GridRunner  [here](https://github.com/HpcGridRunner/HpcGridRunner/releases).

The system runs as a set of Perl scripts, so there’s no need to compile anything.

Additional support is included to leverage  [ParaFly](http://parafly.sourceforge.net/)  to attempt to re-execute any grid-failed commands locally (from within the HpcGridRunner process instead of on the computing grid node where jobs were dispatched). This is useful in cases where some small subset of grid jobs might time-out or need more RAM than allocated on the grid node. If you want to leverage this option, be sure to also install  [ParaFly](http://parafly.sourceforge.net/).

## [](https://github.com/HpcGridRunner/HpcGridRunner.github.io/blob/master/index.asciidoc#configuration)Configuration

HPC GridRunner uses a configuration file system to determine how to interact with your grid computing platform. Example configuration files can be found in the included 'hpc_conf/' directory. Each conf file includes just a handful of attributes that enable the system to work, including:

-   gridtype : the type of grid computing platform being used. (LSF, SGE, PBS, or SLURM) See an example conf for your system.
    
-   cmd : the basic structure of a job submission (ie. using qsub or bsub), indicating the queue to submit to, memory cap, walltime, etc., basically everything that would show up in your command line to submit the job to the grid sans the actual command that would be executed on the node.
    
-   max_nodes : the maximum number of nodes to try to leverage simultaneously on your grid platform. You might set this to a low number if you dont want to oversubscribe to resources, particularly if you have high-RAM requirements. This is up to you. You could leave it as a high number and just let the grid platform itself determine how many jobs should RUN vs. PEND. The total (RUN+PEND) will equal this max_nodes parameter.
    
-   cmds_per_node : your unix commands to be run by HPC GridRunner will be batched according to this number of commands per job submission. So, if you set this to 100, then all 100 commands will be submitted in a single bsub or qsub to the grid. Note, although they are batched, each command will be separately monitored by HPC GridRunner for success/failure status.
    

The contents of an example configuration file 'hpc_conf/Broad_LSF.regev.100.conf' is shown below:

    #-------------------------------------------------------------------------------------------
    # grid type:
    gridtype=LSF
    
    # template for a grid submission
    cmd=bsub -q regevlab -R "rusage[mem=10]"
    # note -e error.file -o out.file are set internally, so dont set them in the above cmd.
    
    # uses the LSF feature to pre-exec and check that the file system is mounted before executing.
    # this helps when you have some misbehaving grid nodes that lost certain file mounts.
    mount_test=T
    
    ##########################################################################################
    # settings below configure the Trinity job submission system, not tied to the grid itself.
    ##########################################################################################
    
    # number of grid submissions to be maintained at steady state by the Trinity submission system
    max_nodes=500
    
    # number of commands that are batched into a single grid submission job.
    cmds_per_node=100
    
    #--------------------------------------------------------------------------------------------
