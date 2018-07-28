## Example, more complex unix commands

I have another file containing a set of unix commands, and they’re slightly more complicated in that they include multiple piped-together commands and we want to capture the output.

My '**commands_ex2.txt**' file has the following commands:

    echo a | wc -c > a.len
    echo ab | wc -c > ab.len
    echo abc | wc -c > abc.len
    echo hello world | wc > h.whatever

Running the system:

     bhaas@tin $ ~/GITHUB/HpcGridRunner/hpc_cmds_GridRunner.pl  -c ./commands_ex2.txt -G ~/GITHUB/HpcGridRunner/hpc_conf/BroadInst_LSF.hour.1.conf
     SERVER: tin.broadinstitute.org, PID: 19267
     $VAR1 = {
            'mount_test' => 'T',
            'grid' => 'LSF',
            'cmd' => 'bsub -q hour -W 4:0 -R "rusage[mem=10]"',
            'max_nodes' => '500',
            'cmds_per_node' => '1'
          };
    CMDS: 4 / 4  [4/500 nodes in use]
    * All cmds submitted to grid.  Now waiting for them to finish.
    CMDS: 4 / 4  [0/500 nodes in use]
    * All nodes completed.  Now auditing job completion status values
    All commands completed successfully.
    Finished.

`All commands completed successfully on the computing grid.`

This time, each command completed successfully. If I look at the contents of my working directory, I see that files were generated according to the commands above:

    -rw-rw-rw- 1 bhaas broad    2 Jan 26 10:37 ab.len
    -rw-rw-rw- 1 bhaas broad    2 Jan 26 10:37 abc.len
    -rw-rw-rw- 1 bhaas broad   24 Jan 26 10:37 h.whatever
    -rw-rw-rw- 1 bhaas broad    2 Jan 26 10:37 a.len

And I can verify their contents:

    bhaas@tin $ cat *len
    2
    3
    4
    bhaas@tin $ cat h.whatever
    1       2      12

So, the system is very flexibile and is designed to execute exactly what you indicate as a unix command in your file of commands.