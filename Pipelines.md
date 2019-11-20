# Pipelines

## Overview

Each clockwork pipeline uses Nextflow to run each stage of its workflow, and
a MySQL database to store information about each sample, and which samples
have had which pipelines run on them. Running one pipeline means one run
of a Nextflow script, which will query the database to find samples that
have not already had that pipeline run on them, it will run the pipeline
on those samples, then update the database accordingly.

All clockwork files are stored in a "pipeline root" directory. Clockwork
chooses the location of the files within this directory. Those files inside
the pipeline root directory should not be moved,
renamed, or deleted by the user. Scripts are available to report the location
of files inside the pipeline root directory for each sample. The pipeline
root directory itself can be moved/renamed because it is a parameter when
running pipelines. 

The pipelines are:

1. Import: imports new data into the tracking database, and FASTQ files on disk.
2. Remove contamination: removes contaminated reads.
3. QC: gathers QC information on the reads using
[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) 
and [BWA MEM](https://github.com/lh3/bwa)/[Samtools](http://www.htslib.org/).
4. Variant calling using
[BWA MEM](https://github.com/lh3/bwa)/[Samtools](http://www.htslib.org/)
and [cortex](https://github.com/iqbal-lab/cortex).
The calls from these two tools are combined and validated to produce
one call set using [minos](https://github.com/iqbal-lab-org/minos).
The output is a
[VCF](http://www.internationalgenome.org/wiki/Analysis/variant-call-format)
file from minos. The unfiltered VCF files from BWA+samtools and Cortex
are also kept.
5. Mykrobe predict: runs mykrobe predict, outputting the JSON
file made by Mykrobe.
6. ENA submission: this submits the decontaminated reads
(output by the remove contamination pipeline) to the
[ENA](https://www.ebi.ac.uk/ena).

IMPORTANT: after importing data, the remove contamination pipeline
should be run to produce decontaminated reads.
All other pipelines use the decontaminated reads as input.


## Running without a database

Clockwork was built to run on tens of thousands of samples,
using a database to track samples and pipeline runs.
However, it is possible to run most of the pipelines
on a single sample at a time without using a database.
Note that a database is required to run the import,
ENA submission, and mykrobe pipelines.
 
If you are not going to use a tracking database, then ignore
the rest of this page and see
[[Pipelines without a database|Pipelines-without-a-database]].

## Database setup

You need to make a config file with the login and database name. Here is an example:

```
[db_login]
user = user_name
password = password
host = host_name
db = name_of_database
```

There can optionally be a line for the port: `port = N`. If this is not
present then the default port is used.

Assuming your config file is called `db.ini`, run this to set up the tracking
database:

    singularity exec clockwork_container.img clockwork make_empty_db db.ini

The pipelines need to find files on disk when using a database.
Make the following directories (you can call them what you like,
but we will use these names throughout this document):

    mkdir Pipeline_root # this is where reads and analysis files are kept long-term
    mkdir Pipeline_refs # where reference genomes are stored
    mkdir Pipeline_spreadsheet_archive # import spreadsheets archived in here


## Set up reference genomes

The pipelines require the following reference sequences:

1. Genomes to use for removing contamination from reads.
2. At least one reference genome to use for QC and variant calling.

There is a script provided in the container that can download reference
files for TB. Or you can provide your own files, by following the
instructions on [[ preparing remove contamination reference data | Preparing-remove-contamination-reference-data ]].
The following instructions are for downloading and setting up reference
files for TB.

Download the reference genomes for contamination removal and variant calling:

    singularity exec clockwork_container.img \
      /clockwork/scripts/download_tb_reference_files.pl ref_data

That will download the data into a new directory called `ref_data`, with
the files in the form needed for the `reference_prepare` command described
next. It takes about 40 minutes to run because it downloads and
processes several GBs of data.

To set up the contamination reference:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --db_config_file db.ini --pipeline_references_root Pipeline_refs \
      --contam_tsv ref_data/remove_contam.tsv \
      --name remove_contam \
      ref_data/remove_contam.fa.gz

Notes:
1. The files in `ref_data` in the above command
are made by the script `download_tb_reference_files.pl`.
2. The command takes around 1.5 hours to run, and uses around 10GB
of RAM. This is because it is running `bwa index` on a large
reference genome, which includes the human genome.


To setup version 3 of the H37Rv reference genome so that we
can use it for the QC and variant calling pipelines:

    singularity exec clockwork_container.img clockwork reference_prepare \
      --db_config_file db.ini --pipeline_references_root Pipeline_refs \
      --name NC_000962.3 \
      ref_data/NC_000962.3.fa

The `ref_data` directory will also contain versions 1 and 2 of H37Rv, should
you wish to use those instead by changing the 3 to a 1 or 2 in the last
two lines of that command. Or you can use your genome of choice by changing
the name and providing your own FASTA file. If you ran the commands above,
in MySQL you should see this:

    select * from Reference;
    +--------------+----------------------+
    | reference_id | name                 |
    +--------------+----------------------+
    |            1 | remove_contam        |
    |            2 | NC_000962.3          |
    +--------------+----------------------+

You need to use the `reference_id` to refer to the references
when running the pipelines, not the name. If you used your own
data, then the names will be whatever you chose when running the
commands.

## Import pipeline

This is only relevant if you are using a database. It imports FASTQ files,
taking metadata from a spreadsheet (in xlsx or TSV format).
Please see
[[this page describing the import spreadsheet format|Import-spreadsheet]].

Run:

    nextflow run nextflow/import.nf \
      -with-singularity clockwork_container.img \
      --dropbox_dir dir_with_spreadheet_and_fastq_files \
      --pipeline_root Pipeline_root \
      --xlsx_archive_dir Pipeline_spreadsheet_archive \
      --db_config_file db.ini \

It will find all spreadsheets called `*.xlsx` or `*.tsv`, and import their
data. IMPORTANT: all imported FASTQ files are moved from the
input directory into clockwork's pipeline root directory structure.

## Remove contamination pipeline

Run this command:

    nextflow run nextflow/remove_contam.nf \
      -with-singularity clockwork_container.img \
      --ref_id 1 \
      --references_root Pipeline_refs \
      --pipeline_root Pipeline_root \
      --db_config_file db.ini

## QC pipeline

Run this command:

    nextflow run nextflow/qc.nf \
      -with-singularity clockwork_container.img \
      --ref_id 2 \
      --references_root  Pipeline_refs \
      --pipeline_root Pipeline_root \
      --db_config_file db.ini


## Variant calling pipeline

Run this command:

    nextflow run nextflow/variant_call.nf \
      -with-singularity clockwork_container.img \
      --ref_id 2 \
      --references_root  Pipeline_refs \
      --pipeline_root Pipeline_root \
      --db_config_file db.ini

## Mykrobe predict pipeline

First, you need to register a mykrobe panel with clockwork.
To register the panel `201901`, which at the time of writing is
the latest built-in panel for mykrobe, run this:

    singularity exec clockwork_container.img clockwork db_add_mykrobe_panel \
    db.ini tb 201901 Pipeline_refs

That updated the database, telling clockwork that we will be using the
`201901` panel. In MySQL you should see this:

    select * from Reference;
    +--------------+---------------+
    | reference_id | name          |
    +--------------+---------------+
    |            1 | remove_contam |
    |            2 | H37Rv         |
    |            3 | 201901        |
    +--------------+---------------+

The newly-added mykrobe panel has `reference_id` `3`.

Now run the mykrobe pipeline using the following command.

    nextflow run nextflow/mykrobe_predict.nf \
      -with-singularity clockwork_container.img \
      --ref_id 3 \
      --references_root Pipeline_refs \
      --pipeline_root Pipeline_root \
      --db_config_file db.ini

## ENA submission

To be documented...


