This small test dataset helps you understand how to run the pipeline and interpret the outputs.

## Quick start — single sample

The easiest way to run the pipeline for one sample:

```bash
# install/update the pipeline
nextflow pull rki-mf1/ont-methylation
# check for the (latest) release version (-r) you want to use
nextflow info rki-mf1/ont-methylation
# run the pipeline
nextflow run rki-mf1/ont-methylation -r 0.0.3 --fasta sample_test.fasta --bam sample_test.bam
```

**Important:** the `--fasta` and `--bam` files must share the same **basename**.  
For example, this is valid:

`sample_test.fasta`  
`sample_test.bam`

But this is **not** valid:

`sample_test.fasta`  
`sample_test_new.bam`

If your FASTA and BAM filenames do not share the same basename, use the `--list` option (shown below).

## Using the `--list` option

To run the pipeline on multiple samples at once, use the `--list` option. The provided test dataset contains three *Klebsiella pneumoniae* references and the corresponding BAM files. The BAMs were produced by basecalling with **Dorado**, including modified-base information (to learn how to basecall with Dorado check [Preparing input: Basecalling with Dorado](Basecalling-with-Dorado)). For this quick tutorial, the files have been subsampled. The total size of the files that will be downloaded is 434 MB.

### Step 1 — download the test data

```bash
wget --no-check-certificate "https://files.de-1.osf.io/v1/resources/bx6dk/providers/osfstorage/?zip=" -O data.zip
unzip data.zip
rm data.zip
``` 

After unzipping, the folder structure will look like this:

`simple_test/`  
`├── barcode01.bam`  
`├── barcode01_reference.fasta`  
`├── barcode02.bam`  
`├── barcode02_reference.fasta`  
`├── barcode03.bam`  
`└── barcode03_reference.fasta`

### Step 2 — download reference and mapping CSVs

Download the CSVs holding the information about reference genomes and the mapping files (for the `--list` input):  

```bash
wget --no-check-certificate https://osf.io/8c7me/download -O references.csv
wget --no-check-certificate https://osf.io/aek69/download -O mappings.csv
```

These two CSV files provide the paths to the reference FASTA files and their corresponding BAM files. Each file should follow the format expected by the pipeline, with one row per sample and matching sample IDs.

### Step 3 — run the pipeline with `--list`

```bash
nextflow run rki-mf1/ont-methylation -r 0.0.3 --list --fasta references.csv --bam mappings.csv -profile local,docker
```

WIP describe the output
