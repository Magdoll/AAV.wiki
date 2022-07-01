Last Updated: 06/30/2022


[Example Datasets, scAAV and ssAAV](https://downloads.pacbcloud.com/public/dataset/AAV/)

*NOTE: if you are using SMRTLink v11 and later, please use the "AAV" mode in Run Design which will run recalladapter --> CCS with heteroduplex detection on the instrument, which will save you tons of computing time!*


***
<a href="#recall">(optional) 0. Recall + CCS from CLR (subread) data, if using SMRTLink prior to v11</a><br>
<a href="#prep">1. Preparing the genome and annotation file</a><br>
<a href="#map">2. Mapping reads to AAV Genome</a><br>
<a href="#sum">3. Summarizing and Plotting Alignment Results</a><br>

***

<a name="recall"/>

## 0. Recall Adapter and CCS re-run if using CLR (subread) data

| recalladapters  | Recalling adapter from CLR data  |
| ---  | --- |
| Required for  |  scAAV (or if there's a mixture of scAAV with ssAAV) |
| Input  | CLR data (`<movie>.subreads.bam,.bam.pbi` and `<movie>.scraps.bam,.bam.pbi`)  | 
| Output  |  Recalled Subreads (`<movie>.recall_subreads.bam`) | 


[recalladapters](https://github.com/PacificBiosciences/recalladapters) is necessary for self-complementary AAV (scAAV) constructs because only one side of the molecule has a SMRT Adapter. Without recalling adapter, multiplexed scAAV data may show poor demultiplexing results (as only one side of the barcode can be found). With proper recall adapter, the new CCS reads should double in read length, and mapping to the AAV construct should show a primary and supplementary alignment that is reverse-complement to each other and covering the whole ITR-to-ITR region.

Make sure the input XML file is straight from the sequencer. A newly generated subreadset might break `recalladapters`.

Use the following command to recall adapters from a CLR (subreads) BAM file:

```
recalladapters \
    -j <threads> \
    --minSnr=2.0 \
    --disableAdapterCorrection \
    --subreadset <movie>.subreadset.xml \
    -o <movie>.recalled
```

For the example scAAV dataset, see the `run.sh` file in [step 1-recall adapters](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/1-recall-adapters/) on the exact commands used to generate the recalled BAM files.

## 0.1 Fix the `recalladapters` output

To upload the recalled data to SMRTlink, the `subreadset.xml` file will need to be regenerated (`recalladapters` produces a broken subreadset). We'll use `dataset create` on the recalled subreads file to make an importable subreadset. `dataset` is available through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda).

```
dataset create \
    --type SubreadSet \
    --generateIndices \
    --name <movie>.recalled.fixed \
    <movie>.recalled.fixed.subreadset.xml
    <movie>.recalled.subreads.bam
```

The new `<movie>.recalled.fixed.subreadset.xml` should now be importable into SMRTlink for CCS.

## 0.2 Re-run CCS after Recall Adapter

| ccs  | Re-run CCS after recalladapters (recommend v6.2.0+)  |
| ---  | --- |
| Required for  |  scAAV |
| Input  | Recalled Subreads (`<movie>.recall_subreads.bam`)  | 
| Output  |  Recalled CCS (`<movie>.hifi_reads.bam`) | 


After `recalladapters`, [CCS](https://ccs.how/) must be re-run. 

In the example dataset, we show how this is run via SMRTLink [script](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/2-recalled-ccs/) that also does de-multiplexing at the same time. 

You can use SMRTLink (or Cromwell workflows) to run CCS (with or without demultiplexing, depending on your sample), since CCS can be time-consuming without proper chunking that can be handled by SMRTLink/Cromwell. See the [SMRTLink Parameter set](https://github.com/Magdoll/images_public/blob/master/AAV_figures/SL_scAAV_recall_CCS_w_demux_SLbeta_133242.png?raw=true) used for this *CCS With Demultiplexing* Run.

For datasets with mixed populations of AAV molecule types (ss and sc), `ccs` should be run using the `--by-strand` option.


<a name="prep"/>

## 1. Preparing the genome and annotation file


The following fasta files (if available) should be combined into a single "genome" fasta file:
* (required) vector (including the AAV vector + plasmid backbone as a single sequence)
* helper plasmid
* repcap plasmid
* host genome (ex: hg38)

*NOTE* the sequence IDs should be free of blank spaces and symbols. Stick with numbers, alphabet letters, and `_` and `-`. If necessary, rename the sequence IDs in the combined fasta file.


Create a `annotation.txt` file according to the following format:
```
NAME=<sequence id>;TYPE={vector|helper|repcap|host|lambda};REGION=<start>-<end>;
```

Only the `vector` annotation is required and must be marked with `REGION=` (the position from ITR to ITR) as well. All other types are optional. 


For example:
```
NAME=myAAV_plasmid;TYPE=vector;REGION=100-2000;
NAME=hg38;TYPE=host;
NAME=myRepCap_plasmid;TYPE=repcap;REGION=500-1500;
NAME=myHelper_plasmid;TYPE=helper;
```




<a name="map"/>

## 2. Mapping reads to AAV Genome

| minimap2  | Map CCS to Genome  |
| ---  | --- |
| Required for  |  all AAV samples |
| Input  | CCS (`<movie>.hifi_reads.fasta`)  | 
| Output  |  Mapped, sorted CCS SAM/BAM file (`<movie>.sorted_mapped.sam|bam`) | 


If you have multiplexed samples, map this per demultiplexed CCS BAM file. 

[pbmm2](https://github.com/PacificBiosciences/pbmm2) is the PacBio wrapper for [minimap2](https://github.com/lh3/minimap2). 



If you use minimap2, the commands are:

```
minimap2 --eqx -ax splice --secondary=no \
   -t <threads> \
   genome.fasta <movie>.hifi_reads.fasta | bamtools sort > <movie>.sorted_mapped.bam

bamtools index <movie>.sorted_mapped.bam
```

NOTE: we need to use the splicing (`-ax splice` or `--preset ISOSEQ`) mode to better capture large deletion events which show up as `N`s in CIGAR.


<a name="sum"/>

## 3. Summarizing and Plotting Alignment Results

You can directly clone the [AAV repo](https://github.com/Magdoll/AAV). You will need to make sure you have the Python and R dependencies. Read the [AAV install section](https://github.com/Magdoll/AAV#installation) to see how to get the dependencies.

```
usage: summarize_AAV_alignment.py [-h] 
                   [--valid_ref_range VALID_REF_RANGE] 
                   [-f RANDOM_FRAC] 
                   [-m MAX_READS] 
                   bam_filename output_prefix

positional arguments:
  bam_filename          Aligned BAM file
  output_prefix         Output prefix

optional arguments:
  -h, --help            show this help message and exit
  --valid_ref_range VALID_REF_RANGE
                        Expected sequencing range, ex: (60,2500). Default: off
  -f RANDOM_FRAC, --random_frac RANDOM_FRAC
                        default: off. Random fraction of alignments to subsample.
  -m MAX_READS, --max_reads MAX_READS
                        default: off. Maximum number of records to process. Can use in conjunction with --random_frac
```

For example, we can run this on the [scAAV bc1001 BAM file](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/3-demux-and-mapped/).

```
python summarize_AAV_alignment.py 
      -f 0.1 -m 10000 demultiplex.bc1001.sorted.bam bc1001
```

The `-f` indicates we are randomly sampling with a 10% chance (since this is a big file) and the script will stop once it has processed 10,000 reads (`-m`). The output files are [bc1001.nonmatch_stat.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/3-demux-and-mapped/bc1001.nonmatch_stat.csv), [bc1001.per_read.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/3-demux-and-mapped/bc1001.per_read.csv), and [bc1001.summary.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/3-demux-and-mapped/bc1001.summary.csv), respectively.

We can now plot the summary into a PDF:

```
Rscript plotAAVreport.R bc1001
```

which generates the [bc1001_AAV_report.pdf report here](https://downloads.pacbcloud.com/public/dataset/AAV/2021-scAAV-CBA-eGFP/3-demux-and-mapped/bc1001_AAV_report.pdf)


For the [ssAAV aligned BAM file](https://downloads.pacbcloud.com/public/dataset/AAV/2021-pAV-CMF-GFP/3-mapped/), we can specify an expected range of where the reads should be coming from in the reference genome:

```
python summarize_AAV_alignment.py \
         pAV_CMV_GFP_recalled_splithetero.mapped.sorted.bam \
         pAV_CMV_GFP_recalled_splithetero \
         --valid_ref_range "(0,2500)" -f 0.01 -m 10000
```

This generates the files [pAV_CMV_GFP_recalled_splithetero.nonmatch_stat.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-pAV-CMF-GFP/3-mapped/pAV_CMV_GFP_recalled_splithetero.nonmatch_stat.csv), [pAV_CMV_GFP_recalled_splithetero.per_read.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-pAV-CMF-GFP/3-mapped/pAV_CMV_GFP_recalled_splithetero.per_read.csv), and [pAV_CMV_GFP_recalled_splithetero.summary.csv](https://downloads.pacbcloud.com/public/dataset/AAV/2021-pAV-CMF-GFP/3-mapped/pAV_CMV_GFP_recalled_splithetero.summary.csv).

We can then plot the results:

```
Rscript plotAAVreport.R pAV_CMV_GFP_recalled_splithetero
```

The results are written to the [pAV_CMV_GFP_recalled_splithetero_AAV_report.pdf here](https://downloads.pacbcloud.com/public/dataset/AAV/2021-pAV-CMF-GFP/3-mapped/pAV_CMV_GFP_recalled_splithetero_AAV_report.pdf)

