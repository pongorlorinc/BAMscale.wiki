The BAMscale "scale" program can generate a scaled coverage track directly from a BAM file. By default, scaling is done based on the total no. of aligned bases divided by the genome size. This means that multiple samples can be scaled separately, one after the other.

**Basic command (example)**

    ./BAMscale scale --bam <INPUT.bam> -t 4

 This command will generate one file in [BigWig](https://genome.ucsc.edu/goldenpath/help/bigWig.html) format.

