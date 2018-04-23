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

