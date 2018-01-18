# Spreadsheet validation

This page is for data submitters. It has instructions for
how to validate an import spreadsheet and data on disk.

## Install the validation script

Important: the validation script is part of the main clockwork code.
However, you do not need to follow the
[[main installation instructions|Installation]]
for installing everything if you only want to run the
validation. Instead, use the recommended method below.

### Install method 1: recommended method

Download the [latest release](https://github.com/iqbal-lab-org/clockwork/releases/)
of the code and navigate to
the Python directory:

    cd python/

If you do have write access to your central Python3
installation, then install the script with:

    python3 setup.py install

Alternatively, use the `--user` option to
install to your home directory:

    python3 setup.py install --user

### Install method 2: Singularity container (not recommended)

If you only want to run the validation, please see
the recommended method above. Alternatively, if you
want to use the Singularity container instead, then
follow the [[main installation instructions|Installation]].
Then replace each call to `clockwork` below, with
`singularity exec clockwork`.

### Check the installation

You should now have a script installed called `clockwork`.
It can run various tasks, but the only one we need is
`validate_spreadsheet`. If the installation was
successful, then you should be able to get the help
message:

```
$ clockwork validate_spreadsheet --help
usage: clockwork validate_spreadsheet <in.xlsx> <data_dir> <errors_out.txt>

Validates import spreadsheet, and checks files in the sheet are on disk, in
the directory data_dir. Writes errors to errors_out.txt -- this will be empty
if no errors found

positional arguments:
  infile         Name of input spreadsheet file
  data_dir       Name of directory containing FASTQ files
  outfile        Name of output file containing any errors found

optional arguments:
  -h, --help     show this help message and exit
  --threads INT  Number of files to calculate md5 sum in parallel. Set to zero
                 to skip md5 checks [1]
```

# A note on filenames

All of the FASTQ files referred to in the spreadsheet should
be in the same directory (or subdirectories of that directory).
For example:
```
my_data/sample.1_1.fq.gz
my_data/sample.1_2.fq.gz
my_data/foo/sample.2_1.fq.gz
my_data/foo/sample.2_1.fq.gz
```
The FASTQ files are all in the root of `my_data/`, or in
a subdirectory called `foo/`.

The filenames used in the spreadsheet should be
```
sample.1_1.fq.gz
sample.1_2.fq.gz
foo/sample.2_1.fq.gz
foo/sample.2_1.fq.gz
```
and the validation script is pointed at the
directory `my_data/`.

# Validating the spreadsheet and data

Assuming the files are in a directory called `my_data` (like
in the previous section), and the spreadsheet is called
`import.xlsx`, run:

```
clockwork validate_spreadsheet import.xlsx my_data/ output.txt
```

This will check the consistency of the spreadsheet and the
files on disk, writing any errors found to the file
`output.txt`. If no errors were found then `output.txt`
will be empty.

## Saving time

The script will check that the md5 sums of all the files
on disk are the same as the md5 sums in the spreadsheet.
This can be very time consuming. There is an option
`--threads` to
run the md5 calculation in parallel, or to skip
the md5 check completely. We recommend that you:

1. run the validation without checking the md5 sums, until
there are no more errors, using the option `--threads 0`.

2. run the validation including the md5 sum checks, using
the option `--threads 1`, `--threads 2`, or
possibly a bigger number.
But beware that setting this number too high will not
give any benefit because there is a limit to reading
files from disk in parallel.

## Error messages

The possible error messages are as follows (to be completed).