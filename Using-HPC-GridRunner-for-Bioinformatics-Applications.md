## Using HPC GridRunner for Bioinformatics Applications

Included with HPC GridRunner is a utility to perform similar generic processing of sequences provided in a multi-fasta file. This is enabled by the script:

   `./BioIfx/hpc_FASTA_GridRunner.pl`

    #######################################################################################################################
    #
    # Required:
    #
    #   --query_fasta|Q <string>       query multiFastaFile (full or relative path)
    #
    #   --cmd_template|T <string>      program command line template:   eg. "/path/to/prog [opts] __QUERY_FILE__ [other opts]"
    #
    #  --grid_conf|G <string>          grid config file (see hpc_conf/ for examples)
    #
    #   --seqs_per_bin|N <int>         number of sequences per partition.
    #
    #   --out_dir|O <string>           output directory
    #
    # Optional:
    #
    #   --prep_only|X                  partion data and create cmds list, but don't launch on the grid.
    #
    #   --parafly                      use parafly to re-exec previously failed grid commands
    #
    ########################################################################################################################

The '`--cmd_template`' parameter enables you to define a command that would be executed on each set of sequences in your input query fasta file. The sequences are batched up into smaller multi-fasta files, each containing '`--seqs_per_bin`' number of sequences, the command described in the '`--cmd_template`' is executed on that partition of sequences, and the output is stored in the '`--out_dir`' specified output directory.

### [](https://github.com/HpcGridRunner/HpcGridRunner.github.io/blob/master/index.asciidoc#example-running-blast)Example running BLAST

>Note: Be sure to already have  [BLAST+](http://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)  installed.

An example of using this to run a blastp search of a set of protein sequences might look like so.

    ./BioIfx/hpc_FASTA_GridRunner.pl \
    --cmd_template "blastp -query __QUERY_FILE__ -db /seq/RNASEQ/DBs/SWISSPROT/current/uniprot_sprot.fasta  -max_target_seqs 1 -outfmt 6 -evalue 1e-5" \
    --query_fasta test.pep \
    -G ../hpc_conf/BroadInst_LSF.test.conf \
    -N 10 -O test_blastp_search

which would report to the terminal:

     Sequences to search: test_blastp_search/grp_0001/1.fa test_blastp_search/grp_0001/2.fa test_blastp_search/grp_0001/3.fa test_blastp_search/grp_0001/4.fa test_blastp_search/grp_0001/5.fa test_blastp_search/grp_0001/6.fa test_blastp_search/grp_0001/7.fa test_blastp_search/grp_0001/8.fa test_blastp_search/grp_0001/9.fa test_blastp_search/grp_0001/10.fa
    There are 10 jobs to run.
    $VAR1 = {
            'mount_test' => 'T',
            'grid' => 'LSF',
            'cmd' => 'bsub -q regevlab -R "rusage[mem=2]" ',
            'max_nodes' => '500',
            'cmds_per_node' => '1'
          };
    CMDS: 10 / 10  [10/500 nodes in use]
    * All cmds submitted to grid.  Now waiting for them to finish.

    CMDS: 10 / 10  [0/500 nodes in use]
    * All nodes completed.  Now auditing job completion status values
    All commands completed successfully.
    Finished.

    All commands completed successfully on the computing grid.
    SUCCESS:  all commands completed succesfully. :)

All the output was set to be placed in a '`test_blastp_search/`' directory, according to my command above. This directory was automatically created and I can examine the contents like so:

    bhaas@venustum $ find test_blastp_search
    test_blastp_search
    test_blastp_search/grp_0001
    test_blastp_search/grp_0001/10.fa.ERR
    test_blastp_search/grp_0001/2.fa
    test_blastp_search/grp_0001/1.fa.ERR
    test_blastp_search/grp_0001/5.fa.ERR
    test_blastp_search/grp_0001/3.fa
    test_blastp_search/grp_0001/8.fa.ERR
    test_blastp_search/grp_0001/6.fa.ERR
    test_blastp_search/grp_0001/7.fa.ERR
    test_blastp_search/grp_0001/10.fa.OUT
    test_blastp_search/grp_0001/3.fa.ERR
    test_blastp_search/grp_0001/4.fa.ERR
    test_blastp_search/grp_0001/6.fa
    test_blastp_search/grp_0001/9.fa.ERR
    test_blastp_search/grp_0001/7.fa.OUT
    test_blastp_search/grp_0001/6.fa.OUT
    test_blastp_search/grp_0001/4.fa.OUT
    test_blastp_search/grp_0001/5.fa
    test_blastp_search/grp_0001/8.fa.OUT
    ...

My original '**test.pep**' multi-fasta file was partitioned into a number of **.fa** files shown above, with each **.fa** file containing 10 sequences (according to my '-`N 10`' parameter setting). **Blastp** was executed on each **.fa** file, with the output captured in each **.fa.OUT file**, and any error messages (anything blast writes to the stderr stream) captured as **.fa.ERR.**

To capture all my blast results and put them in a single file, I would execute the following:

    find test_blastp_search -name "*.fa.OUT" -exec cat {} \; > all.blast.out

and now I have a single output containing all the blast results for further study.

### [](https://github.com/HpcGridRunner/HpcGridRunner.github.io/blob/master/index.asciidoc#example-running-pfam-searches)Example running Pfam searches

>Note: Be sure to have  [hmmer3](http://hmmer.janelia.org/)  and Pfam databases installed.

I can run a Pfam search like so:

    ./BioIfx/hpc_FASTA_GridRunner.pl \
    --cmd_template "hmmscan --cpu 8 --domtblout __QUERY_FILE__.domtblout /seq/RNASEQ/DBs/PFAM/current/Pfam-A.hmm __QUERY_FILE__" \
    --query_fasta test.pep \
    -G ../hpc_conf/BroadInst_LSF.test.conf \
    -N 10 -O test_pfam_search

which reports to the terminal:

    Sequences to search: test_pfam_search/grp_0001/1.fa test_pfam_search/grp_0001/2.fa test_pfam_search/grp_0001/3.fa test_pfam_search/grp_0001/4.fa test_pfam_search/grp_0001/5.fa test_pfam_search/grp_0001/6.fa test_pfam_search/grp_0001/7.fa test_pfam_search/grp_0001/8.fa test_pfam_search/grp_0001/9.fa test_pfam_search/grp_0001/10.fa
    There are 10 jobs to run.
    $VAR1 = {
            'mount_test' => 'T',
            'grid' => 'LSF',
            'cmd' => 'bsub -q regevlab -R "rusage[mem=2]" ',
            'max_nodes' => '500',
            'cmds_per_node' => '1'
          };
    CMDS: 10 / 10  [10/500 nodes in use]
    * All cmds submitted to grid.  Now waiting for them to finish.
    CMDS: 10 / 10  [0/500 nodes in use]
    * All nodes completed.  Now auditing job completion status values
    All commands completed successfully.
    Finished.

    All commands completed successfully on the computing grid.
    SUCCESS:  all commands completed succesfully. :)

I find a '**test_pfam_search/**' directory created and that has the following contents:

    bhaas@venustum $ find test_pfam_search
    test_pfam_search
    test_pfam_search/grp_0001
    test_pfam_search/grp_0001/5.fa.domtblout
    test_pfam_search/grp_0001/3.fa.domtblout
    test_pfam_search/grp_0001/4.fa.domtblout
    test_pfam_search/grp_0001/10.fa.ERR
    test_pfam_search/grp_0001/2.fa
    test_pfam_search/grp_0001/1.fa.ERR
    test_pfam_search/grp_0001/6.fa.domtblout
    test_pfam_search/grp_0001/5.fa.ERR
    test_pfam_search/grp_0001/3.fa
    test_pfam_search/grp_0001/8.fa.ERR
    test_pfam_search/grp_0001/8.fa.domtblout
    test_pfam_search/grp_0001/1.fa.domtblout
    test_pfam_search/grp_0001/6.fa.ERR
    test_pfam_search/grp_0001/7.fa.ERR
    test_pfam_search/grp_0001/10.fa.OUT
    test_pfam_search/grp_0001/2.fa.domtblout
    test_pfam_search/grp_0001/9.fa.domtblout
    ...

In this case, the command template directed hmmscan to create a .domtblout file for each .fa sequence set containing the Pfam domain hits. We can capture these outputs and put them in a single file like so:

    find test_pfam_search/ -name "*.fa.domtblout" -exec cat {} \; > all_pfam_results.out

and now I have all the pfam domain hits in a single file for use in downstream analyses or applications.