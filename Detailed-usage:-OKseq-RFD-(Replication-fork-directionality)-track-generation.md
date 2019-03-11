Generating RFD track and scaled Watson/Crick strand coverage tracks is a one step process with BAMscale. As input, you need an OK-seq BAM file, specify the RFD operation, and set a binsize. Generally, the bin size is set to 10k.

**Basic command (example)**

    ./BAMscale scale --bam <INPUT_OKseq.bam> --operation rfd --binsize 10000 -t 4

Specifying "-t 4" tells BAMscale, to use 4 processing threads, instead of the default 1. Each chromosome is processed by one thread, so in this example, 4 chromosomes are processed in parallel. Note: increasing no. of threads over 4 might not increase performance substantially ([benchmarks](https://github.com/pongorlorinc/BAMscale/wiki/Benchmarking)).

This command will generate three files in [BigWig](https://genome.ucsc.edu/goldenpath/help/bigWig.html) format:

    1. RFD scaled coverage
    2. forward-oriented (Watson strand) scaled coverage track 
    3. reverse-oriented (Crick strand) scaled coverage track 

**comparison with a published dataset**

Here is a small comparison from OK-seq in mouse published [here](https://www.ncbi.nlm.nih.gov/pubmed/30078706).
(_Generating the coverage tracks took ~1minute using 4 threads_). A detailed walkthrough of the processing can be seen below!

### FIGURE goes in here (IGV screenshot)


**_warning_**:
When using this function, process **_one_** file at a time (otherwise the program will just immediately exit).****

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

    samtools index SRR7440353.sorted.dedup.bam

### 4) Generating RFD track and scaled Watson/Crick strand coverage tracks

    ./BAMscale scale --bam SRR7440353.sorted.dedup.bam --operation rfd --binsize 10000