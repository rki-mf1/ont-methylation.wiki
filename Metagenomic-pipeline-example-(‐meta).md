This small test dataset helps you understand how to run the pipeline with the -meta option for a metagenomic assembly. 

The -meta option is designed for **finding DNA modification motifs in metagenomes**. In this scenario, **assembly and binning should be performed separately** before running the pipeline. 

As input for the pipeline, you will need:

1. A **BAM file** produced by **Dorado** that contains the basecalled reads with modified-base information.  
2. A **FASTA file** obtained from your metagenomic assembly (we recommend using **Flye with -meta** for this step).  
3. A **bin folder**, where each bin is already separated into different FASTA files representing individual genomes.  

This example dataset demonstrates how to perform this analysis using pre-assembled and binned data. The pipeline will process the BAM and FASTA files, linking them with the corresponding bins to detect motifs in each metagenomic bin.

### Download the test data

```bash
wget --no-check-certificate "https://files.de-1.osf.io/v1/resources/dxwzq/providers/osfstorage/?zip=" -O meta_data.zip
unzip meta_data.zip
rm meta_data.zip
```

After unzipping, the folder structure will look like this:

`metagenome.fasta`  
`metagenome.bam`  
`bins_folder/  `  
`├── bin1.fasta `  
`├── bin2.fasta `  
`└── bin3.fasta`  


### Step 2 — run the pipeline with --list (-meta)

```bash
nextflow run rki-mf1/ont-methylation -r 0.0.3 --list --fasta metagenome.fasta --bam metagenome.bam -meta --bin_folder bins_folder
-profile local,docker
```
