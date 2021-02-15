## Demultiplexing
### 1. Preparing for the SampleSheet.csv file
* Bulk (BK):

   - One Primer or Two Primer Only:
        - /projects/ps-epigen/nextSeq/210203_NB501692_0083_AH2WYVBGXH/Data/Fastqs/SampleSheet.csv
   - Mixed two primers with one primer: 
        1. /projects/ps-epigen/nextSeq/201002_NB501692_0044_AHTJF7BGXG/Data/Fastqs/OnePrimer/SampleSheet.csv
        2. /projects/ps-epigen/nextSeq/201002_NB501692_0044_AHTJF7BGXG/Data/Fastqs/TwoPrimers/SampleSheet.csv
* 10xRNA (TR), 10xATAC (TA), 10x_mix_RNA_ATAC (TM):

    /projects/ps-epigen/nextSeq/200928_NB501692_0043_AHFGWCAFX2/Data/Fastqs/SampleSheet_I1.csv
* snATAC_v2 (S2):

    1. /projects/ps-epigen/nextSeq/201116_NB501692_0062_AH32MNBGXH/Data/Fastqs/SampleSheet_I1.csv
    2. /projects/ps-epigen/nextSeq/201116_NB501692_0062_AH32MNBGXH/Data/Fastqs/SampleSheet_I2.csv

### 2. Preparing for the extra parameter file for 10xRNA (TR), 10xATAC (TA), 10x_mix_RNA_ATAC (TM):

* /projects/ps-epigen/nextSeq/200918_NB501692_0039_AHFHYHAFX2/Data/Fastqs/extraPars.txt
* Or leave it blank

### 3. Run demultiplexing script (including updating corresponding fields in nextseq_app_runinfo table)
* Bulk (BK) and bulk_10xATAC (BT): https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/runBcl2fastq.sh

```
runBcl2fastq.sh runinfo.Flowcell_ID /projects/ps-epigen/nextSeq/ request.user.email
```
> 1. [convertTASampleSheet.py](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/convertTASampleSheet.py) to change SampleSheet.csv to SampleSheet_expand.csv, the content will be different only when it contains the index from [chromium-shared-sample-indexes-plate](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/data/nextseq_app/barcodes/chromium-shared-sample-indexes-plate.csv), e.g. /projects/ps-epigen/nextSeq/190404_NB501692_0122_AHK3FHAFXY/Data/Fastqs/SampleSheet_expand.csv

> 2. runBcl2fastq.pbs (/projects/ps-epigen/software/bin/runBcl2fastq.pbs): including updateRunStatus, bcl2fastq command, copy fastq to final folder (/home/zhc268/data/seqdata), updateReadsNumberPerRun and updateRunReads


* 10xRNA(TR): https://github.com/epigen-UCSD/epigen_ucsd_django/tree/master/utility/runDemux10xRNA.sh
```
runDemux10xRNA.sh runinfo.Flowcell_ID /projects/ps-epigen/nextSeq/ request.user.email
```

> 1. runDemux10xRNA.pbs (/projects/ps-epigen/software/bin/runDemux10xRNA.pbs): including updateRunStatus, mkfastq command (read extraPars.txt), symlink fastq (~/data/seqdata/), updateReadsNumberPerRun and updateRunReads

* 10xATAC (TA): https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/runDemux10xATAC.sh
```
runDemux10xATAC.sh runinfo.Flowcell_ID /projects/ps-epigen/nextSeq/ request.user.email
```
> 1. runDemux10xATAC.pbs(/projects/ps-epigen/software/bin/runDemux10xATAC.pbs): including updateRunStatus, mkfastq command (read extraPars.txt), symlink fastq (~/data/seqdata/), updateReadsNumberPerRun and updateRunReads

* 10x_mix_RNA_ATAC (TM): https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/runDemux10xATAC_RNA.sh
```
runDemux10xATAC_RNA.sh runinfo.Flowcell_ID /projects/ps-epigen/nextSeq/ request.user.email
```
> 1. [convertTASampleSheet.py](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/convertTASampleSheet_TT.py) and [convertTASampleSheet_TT.py](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/convertTASampleSheet_TT.py) to change SampleSheet.csv to SampleSheet_rna_expand.csv and SampleSheet_rna_expand_TT, the index sequence is in  [chromium-shared-sample-indexes-plate](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/data/nextseq_app/barcodes/chromium-shared-sample-indexes-plate.csv) and [Dual_Index_Kit_TT_Set_A](https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/data/nextseq_app/barcodes/Dual_Index_Kit_TT_Set_A.csv)
> 2. runDemux10xATAC_RNA.pbs (/projects/ps-epigen/software/bin/runDemux10xATAC_RNA.pbs): including updateRunStatus, split rna and atac libraries("SI-GA" for single-index RNA,"SI-TT" for dual-index RNA, "SI-NA" for atac), mkfastq command(read extraPars.txt),bcl2fastq (for rna, no extraPars)command, symlink fastq to final folder (~/data/seqdata/), updateReadsNumberPerRun and updateRunReads


## Run setQC
### 1. preparing for the setStatusFile file (.Set_xxx.txt)

/projects/ps-epigen/outputs/setQCs/.Set_875.txt
### 2. Run setQC script
* ATAC-seq: https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/runSetQC.sh
```
runSetQC.sh setinfo.set_id request.user.email re.sub(r"[\)\(]", ".", setinfo.set_name)
```
* ChIP-seq: https://github.com/epigen-UCSD/epigen_ucsd_django/blob/master/utility/runSetQC_chipseq.sh
```
runSetQC_chipseq.sh setinfo.set_id request.user.email re.sub(r"[\)\(]", ".", setinfo.set_name
```