This small test dataset helps you understand how to run the pipeline with the -meta option with a metagenomic assembly.

**Important:** for the -meta option, the --fasta file should be a polished assembly from the metagenomic pipeline (we recommend Flye with -meta) and the --bam file should come from Dorado [Preparing input: Basecalling with Dorado](Basecalling-with-Dorado)). The BAM and FASTA must share the same **basename**.  

For example, this is valid:

metagenome.fasta  
metagenome.bam

But this is **not** valid:

metagenome_reference.fasta  
metagenome.bam

### Step 1 — download the test data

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
-profile local,docke
```
