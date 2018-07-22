## Running HPC GridRunner
The simplest way to run HPC GridRunner is to have a file containing a list of unix commands to be executed, and to give that file as a parameter to the 'hpc_cmds_GridRunner.pl' script. **Usage is shown below**:

 `./hpc_cmds_GridRunner.pl`

    ################################################################
    # Required:
    #
    #  -c <string>        file containing list of commands
    #  --grid_conf|G <string>   grid config file
    #
    # Optional:
    #
    #  --parafly          if any grid commands fail on the grid, try rerunning
    #                     them locally using ParaFly (second chance to succeed).
    #                     This requires that ParaFly be installed and in your PATH
    #                     Get ParaFly here: http://parafly.sourceforge.net/
    #
    ####################################################################

For example, imagine a command file called '**myCommands.txt'** that contains the following:

    echo hello1
    echo hello2
    echo hello3
    echoXX hello4

You would execute this file of commands on your computing grid like so:

    hpc_cmds_GridRunner.pl -c myCommands.txt -G /path/to/grid.conf

Your grid.conf file could be set up to have 'cmds_per_node=1', such that each command line in that text file will be launched on a different compute node.

The results would look like so:

    bhaas@tin $ ~/GITHUB/HpcGridRunner/hpc_cmds_GridRunner.pl  -c ./myCommands.txt -G ~/GITHUB/HpcGridRunner/hpc_conf/BroadInst_LSF.hour.1.conf
    SERVER: tin.broadinstitute.org, PID: 24527
     $VAR1 = {
           'mount_test' => 'T',
           'grid' => 'LSF',
           'cmd' => 'bsub -q hour -W 4:0 -R "rusage[mem=10]"',
           'max_nodes' => '500',
           'cmds_per_node' => '1'
         };
    CMDS: 4 / 4  [4/500 nodes in use]
    * All cmds submitted to grid.  Now waiting for them to finish.

    Failures encountered:
    num_success: 3  num_fail: 1     num_unknown: 0
    Finished.

    1 commands failed during grid computing.
    -failed commands written to: ./myCommands.txt.hpc-cache_success.__failures

    Error, not all commands could complete successfully... cannot continue.

See that **1** of the jobs failed, and check the contents of the corresponding file mentioned directly above:

    bhaas@tin $ cat ./myCommands.txt.hpc-cache_success.__failures
        echoXX hello4

and it’s clear that my command '**echoXX hello4**' failed…​ and of course, I made that command to fail on purpose as there is no echoXX command, and so this serves to demonstrate what to expect when you have some subset of jobs that fail in execution.