
## Quantifying peak scores

BAMscale can quantify a set of peaks in BED format from one or multiple BAM files. The output files are raw read counts, as well as FPKM, library and TPM [normalized](https://github.com/pongorlorinc/BAMscale/wiki/Peak-quantifying/_edit#normalization-of-read-counts) peak scores (one file for each).
A tutorial can be found [here](https://github.com/pongorlorinc/BAMscale/wiki/Detailed-usage:-Quantifying-peak-coverages-from-multiple-BAM-files).


For more detail, go [here](https://github.com/pongorlorinc/BAMscale/wiki/Peak-quantifying).

**Basic command (example)**

    ./BAMscale cov --bed <preaks.bed> --bam <SAMPLE1.bam> --bam <SAMPLE2.bam> ... --bam <SAMPLEn.bam>

This will output four tables with the quantified peaks:

    1) FPKM normalization
    2) Library size normalized
    3) TPM normalized
    4) Raw read counts

## Generating scaled coverage tracks

