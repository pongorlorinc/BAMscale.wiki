The BAMscale "scale" program can generate a scaled coverage track directly from a BAM file. By default, scaling is done based on the total no. of aligned bases divided by the genome size. This means that multiple samples can be scaled separately, one after the other.

**Basic command (example)**

    ./BAMscale scale --bam <INPUT.bam> -t 4

 This command will generate one file in [BigWig](https://genome.ucsc.edu/goldenpath/help/bigWig.html) format.

Specifying "-t 4" tells BAMscale, to use 4 processing threads, instead of the default 1. Each chromosome is processed by one thread, so in this example, 4 chromosomes are processed in parallel. Note: increasing no. of threads over 4 might not increase performance substantially ([benchmarks](https://github.com/pongorlorinc/BAMscale/wiki/Benchmarking)).

**comparison with a published dataset**

As a comparison, we will process data from [here](https://www.ncbi.nlm.nih.gov/pubmed/29395061).
(_Generating the coverage tracks took ~3 minute3 using 4 threads_). A detailed walkthrough of the processing can be seen below!



## Preparing input data for BAMscale

SRR5831757
SRR5831755

### 1) Download files from SRA in fastq format
Download 

     fasterq-dump SRR5831757 --split-3
     fasterq-dump SRR5831755 --split-3

### 2) Aligning reads with BWA mem

    bwa mem -t 8 <hg19.idx> SRR5831755_1.fastq SRR5831755_2.fastq \
        | samtools view -Sbh > CEM_CPT0h.unsorted.bam

    bwa mem -t 8 <hg19.idx> SRR5831757_1.fastq SRR5831757_2.fastq \
        | samtools view -Sbh > CEM_CPT4h.unsorted.bam

### 3) Sorting reads and marking duplicates

    samtools sort -o CEM_CPT0h.sorted.bam CEM_CPT0h.unsorted.bam

    samtools index CEM_CPT0h.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=CEM_CPT0h.sorted.bam \
          O=CEM_CPT0h.sorted.dedup.bam \
          M=CEM_CPT0h.sorted.dedup.metrics

    samtools index CEM_CPT0h.sorted.dedup.bam

    samtools sort -o CEM_CPT4h.sorted.bam CEM_CPT4h.unsorted.bam

    samtools index CEM_CPT4h.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=CEM_CPT4h.sorted.bam \
          O=CEM_CPT4h.sorted.dedup.bam \
          M=CEM_CPT4h.sorted.dedup.metrics

    samtools CEM_CPT4h.sorted.dedup.bam

### 4) Generating Rscaled coverage tracks

    ./BAMscale scale --bam CEM_CPT0h.sorted.dedup.bam -t 4
    ./BAMscale scale --bam CEM_CPT4h.sorted.dedup.bam -t 4
