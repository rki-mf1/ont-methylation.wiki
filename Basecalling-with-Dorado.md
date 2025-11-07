
Your Nanopore data needs to be basecalled in a methylation-aware way to be usable as input for the pipeline. [Dorado](https://github.com/nanoporetech/dorado) is the official open-source basecaller for Oxford Nanopore reads. To basecall pod5 files, it is strongly recommended to use the v5 models in super high accuracy mode (SUP), as these include detection for 6mA, 5mC, and 4mC modifications.

The following command will download the most recent models with super accuracy mode, using the methylation models for 6mA, 4mC and 5mC as well, and run Dorado. 

```bash
dorado basecaller sup,6mA,4mC_5mC <pod5_folder_path> >  results.bam
```
   
Alternatively, you can download specific models individually. In this case, you would need to download the basecalling model and the methylation models separately, then modify the Dorado command accordingly:
   
```bash
dorado download --model dna_r10.4.1_e8.2_400bps_sup@v5.0.0
dorado download --model dna_r10.4.1_e8.2_400bps_sup@v5.0.0_6mA@v1
dorado download --model dna_r10.4.1_e8.2_400bps_sup@v5.0.0_4mC_5mC@v1
```

Once the models are downloaded, you can run Dorado using the command below, specifying the basecalling model and adding the methylation models for modified bases:

```bash
dorado basecaller dna_r10.4.1_e8.2_400bps_sup@v5.0.0 <pod5_folder_path> --modified-bases-models dna_r10.4.1_e8.2_400bps_sup@v5.0.0_6mA@v1,dna_r10.4.1_e8.2_400bps_sup@v5.0.0_4mC_5mC@v1  > results.bam
```

#### Using Dorado duplex

Another option is to basecall with Dorado in duplex mode, which has recently been updated to support modification detection.

```bash
dorado duplex sup,6mA,4mC_5mC <pod5_folder_path> > results.bam
```

The `dx` tag in the BAM record allows you to distinguish between simplex and duplex reads. You can use this tag to filter out redundant reads if necessary.

However, it is not yet clear if duplex basecalling offers significant benefits for downstream analysis, as modification calls are still made on only one DNA strand.

#### Basecalling with LARRI
Alternatively, [**LARRI**](https://github.com/rki-mf1/LARRI), another pipeline we developed, supports basecalling and assembly directly from pod5 files. It is possible to run the pipeline to simply basecall the pod5, also calling for methylation:

```bash
nextflow run rki-mf1/LARRI -r 0.0.1 --pod5 <pod5_folder_path> --basecalling --modifications
```