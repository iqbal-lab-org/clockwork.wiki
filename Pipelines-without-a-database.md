# Pipelines without a database

Many of the pipelines can be run on a per-sample basis, which
does not require the use of a database. This page describes
how to run those pipelines.

## Remove contamination

### Setting up reference data

The input is a pair of FASTQ files. This pipeline removes
contaminated reads, and reports on the counts of reads
kept and removed.

First, reference data are required. The clockwork container
includes a script that can download reference data for _M. tuberculosis_.
It is also possible to use your own reference data by following the
instructions on
[[ preparing remove contamination reference data | Preparing-remove-contamination-reference-data ]].
The following instructions are for downloading and setting up reference
files for TB.

Run this command to download the reference data:

    singularity exec clockwork_container.img \
      /clockwork/scripts/download_tb_reference_files.pl ref_data

That will download the data into a new directory called `ref_data`, with
the files in the form needed for the `reference_prepare` command described
next. It takes about 40 minutes to run because it downloads and
processes several GBs of data.

To set up the contamination reference:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --contam_tsv ref_data/remove_contam.tsv \
      --outdir Ref.remove_contam
      ref_data/remove_contam.fa.gz

That makes a directory called `Ref.remove_contam`, which
is then used as the reference data when running the remove contamination pipeline.
Note that `reference_prepare` takes around 1.5 hours to run, and uses around 10GB
of RAM. This is because it is running `bwa index` on a large
reference genome, which includes the human genome.


### Running the remove contamination pipeline

Assuming that you have made a directory called
`Ref.remove_contam`  following the above instructions,
use this command to run the pipeline on a pair of FASTQ files:

    nextflow run nextflow/remove_contam.nf \
      -with-singularity clockwork_container.img \
      --ref_fasta Ref.remove_contam/ref.fa \
      --ref_metadata_tsv Reference.remove_contam/remove_contam_metadata.tsv \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --outprefix remove_contam.out

where the forward and reverse reads files are called `reads_{1,2}.fastq`,
and the results will be written to files called `remove_contam.out.*`.

## QC

This runs FASTQ, and also maps to a reference genome and runs
`samtools stats` and `plot-bamstats` to generate more stats and QC plots.

You need a FASTA file with your reference genome. If you ran the
earlier command to download TB data, then you will have version 3
of the H37Rv reference file `ref_data/NC_000962.3.fa`. Or you
can provide your own FASTA file.

First prepare the reference genome with this command:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --outdir Ref.QC_and_map \
      ref_data/NC_000962.3.fa

That command only needs to be run once, making a directory
called `Ref.QC_and_map`, which
is then used as the reference data when running the
QC and variant call pipelines.

Run the QC pipeline with this command:

    nextflow run nextflow/qc.nf \
      -with-singularity clockwork_container.img \
      --ref_fasta Ref.QC_and_map/ref.fa \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --output_dir qc_out


## Variant calling

This calls variants on one sample. It uses the same
reference directory that was created above in the QC
section (using the `clockwork reference_prepare` command).

Run the pipeline with:

    nextflow run nextflow/variant_call.nf \
      -with-singularity clockwork_container.img \
      --ref_dir Ref.QC_and_map/ \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --output_dir variant_call_out \
      --sample_name my_sample

Note: `my_sample` (change as appropriate for your sample) will
be used as the sample name in the produced VCF files.