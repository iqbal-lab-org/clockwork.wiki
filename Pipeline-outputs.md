# Getting output files

If you ran the pipelines [without a database](Pipelines-without-a-database), then the output files
will be written to the output directory specified in the command that was
run (the option `--outprefix` or `--outdir` depending on the pipeline).

If you used a database, then the script `clockwork find_data` can be run to
make a tab-delimited file of sample information and directories on disk.
The general usage, which will output sample identifiers and directories/files
on disk is:
```
clockwork find_data db.ini Pipeline_root/ > out.tsv
```
where `db.ini` and `Pipeline_root/` are as described in the
[Pipelines](Pipelines) page.

All files (reads, any pipeline outputs) for one isolate are stored in a 
directory, specified by the `isolate_directory` column.
The original and decontaminated reads are stored in the `Reads/`
directory.

# Remove contamination
A `Reads/` directory for a sample that has had the remove contamination
pipeline run contains these files:
* `reads.original.1.1.fq.gz`, `reads.original.1.2.fq.gz` - the original reads files
* `reads.contam.1.1.fq.gz`, `reads.contam.1.2.fq.gz` - the reads classified as contamination
* `reads.remove_contam.1.1.fq.gz`, `reads.remove_contam.1.2.fq.gz` - decontaminated reads
* `reads.remove_contam.1.counts.tsv` - a tab-delimited file containing counts of how the reads were classified.

Example made-up counts TSV file:
```
Name                            Is_contam  Reads
Human                           1          5
TB                              0          100000
Virus                           1          10
Unmapped                        0          100
Reads_kept_after_remove_contam  0          100100
```
Depending on the remove contamination reference used, the contents may look different.
The reference sequences are grouped - the `Name` column is the name
of the group. `Is_contam` value `0` means reads will not be removed,
and a vlue of `1` means that they are.
In this example, there were 5 human reads and 10 virus reads removed.
There were 100000 TB and 100 unmapped reads, all of which were retained.




# QC
To be completed

# Variant call
To be completed
