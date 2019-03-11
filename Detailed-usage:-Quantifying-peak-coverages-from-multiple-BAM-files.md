# WORK in progress!!!

A detailed description can be found [here](https://github.com/pongorlorinc/BAMscale/wiki/Peak-quantifying)

Quantification of peaks is a one step process with BAMscale. As input, you need a bed file, with peaks to quantify, and one or more BAM files.

**Basic command (example)**

    ./BAMscale cov --bed <preaks.bed> --bam <SAMPLE1.bam> --bam <SAMPLE2.bam> ... --bam <SAMPLEn.bam>

This command will generate for files containing the quantified peaks:

    1. raw peak coverages
    2. FPKM normalized peaks 
    3. TPM normalized peaks
    4. library-size normalized peaks

## Preparing input data for BAMscale

### 1) Download files from SRA in fastq format
Download 

     fasterq-dump SRR7440353 --split-3

### 2) Aligning reads with BWA mem

    bwa mem -t 8 <mm10.idx> SRR7440353_1.fastq SRR7440353_2.fastq \
        | samtools view -Sbh > SRR7440353.unsorted.bam

### 3) Sorting reads and marking duplicates

    samtools sort -o SRR7440353.sorted.bam SRR7440353.unsorted.bam

    samtools index SRR7440353.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=SRR7440353.sorted.bam \
          O=SRR7440353.sorted.dedup.bam \
          M=SRR7440353.sorted.dedup.metrics

    samtools SRR7440353.sorted.dedup.bam
