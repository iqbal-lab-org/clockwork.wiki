# Pipelines without a database

Many of the pipelines can be run on a per-sample basis, which
does not require the use of a database. This page describes
how to run those pipelines.

## Remove contamination

The input is a pair of FASTQ files. This pipeline removes
contaminated reads, and reports on the counts of reads
kept and removed.

First, reference data are required. The clockwork container
includes reference data for _M. tuberculosis_. It is
possible to use your own reference data (to be documented).
Run this command to generate a directory of input data:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --contam_tsv /clockwork/reference_genomes/remove_contam.tsv \
      --outdir Reference.remove_contam \
      /clockwork/reference_genomes/remove_contam.fa.gz

Note: the files in `/clockwork/` are in the container.
You should not expect them to be present on your host.

The previous command made a directory called `Reference.remove_contam`, which
is then used as the reference data when running the remove contamination pipeline.

Use this command to run the pipeline on a pair of FASTQ files:

    nextflow run nextflow/remove_contam.nf \
      -with-singularity clockwork_container.img \
      --ref_fasta Reference.remove_contam/ref.fa \
      --ref_metadata_tsv Reference.remove_contam/remove_contam_metadata.tsv \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --outprefix OUT

## QC

This runs FASTQ, and also maps to a reference genome and runs
`samtools stats` and `plot-bamstats` to generate more stats and QC plots.

First prepare the reference genome with this command:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --outdir Reference.NC_000962.3 \
      /clockwork/reference_genomes/NC_000962.3.fa 

Note: `/clockwork/reference_genomes/NC_000962.3.fa` is inside the
container, and is the _M. tuberculosis_ H37Rv reference genome.
You can provide your own FASTA file instead.

The previous command only needs to be run once, making a directory
called `Reference.NC_000962.3`, which
is then used as the reference data when running the
QC and variant call pipelines.

Run the QC pipeline with this command:

    nextflow run nextflow/qc.nf \
      -with-singularity clockwork_container.img \
      --ref_fasta Reference.NC_000962.3/ref.fa \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --output_dir qc_out


## Variant calling

This calls variants on one sample. It uses the same
reference directory that was created above in the QC
section (using the `clockwork reference_prepare` command).

Run the pipeline with:

    nextflow run nextflow/variant_call.nf \
      -with-singularity clockwork_container.img \
      --ref_dir Reference.NC_000962.3/ \
      --reads_in1 reads_1.fastq --reads_in2 reads_2.fastq \
      --output_dir variant_call_out \
      --sample_name my_sample

Note: `my_sample` (change as appropriate for your sample) will
be used as the sample name in the produced VCF files.