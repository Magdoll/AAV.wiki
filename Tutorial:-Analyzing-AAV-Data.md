Last Updated: 09/22/2021


[Example Dataset: self-complementary AAV (scAAV)](https://downloads.pacbcloud.com/public/dataset/IsoSeq_sandbox/2021_AAV_share/lib2_scAAV_CBA_eGFP/)

## 1. Recall Adapter from CLR Data

| recalladapters  | Recalling adapter from CLR data  |
| ---  | --- |
| Required for  |  scAAV |
| Input  | CLR data (`<movie>.subreads.bam|.bam.pbi` and `<movie>.scraps.bam|.bam.pbi`)  | 
| Output  |  Recalled Subreads (`<movie>.recall_subreads.bam`) | 


[recalladapters](https://github.com/PacificBiosciences/recalladapters) is necessary for self-complementary AAV (scAAV) constructs because only one side of the molecule has a SMRT Adapter. Without recalling adapter, multiplexed scAAV data may show poor demultiplexing results (as only one side of the barcode can be found). With proper recall adapter, the new CCS reads should double in read length, and mapping to the AAV construct should show a primary and supplementary alignment that is reverse-complement to each other and covering the whole ITR-to-ITR region.

Use the following command to recall adapters from a CLR (subreads) BAM file:

```
recalladapters \
    -j <threads> \
    --minSnr=2.0 \
    --disableAdapterCorrection \
    --subreadset <movie>.subreads.bam \
    -o <movie>.recalled_subreads.bam
```