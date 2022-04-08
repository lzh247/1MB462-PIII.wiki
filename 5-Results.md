Here goes something. 

**Trimmomatic**<br>
Trimming to remove adapters and low quality portions of the sequences, as a result of imperfect sequencing technologies. <br>
Trimming with -threads 5 -phred33 and LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36. The parameters are retrieved from the Trimmomatic Manual for Paired End reads. <br>
-threads: Number of threads. <br>
-phred33: Base quality encoding. <br>
-LEADING: Remove low quality from the beginning, specify minimum quality required to keep a base. <br>
-TRAILING: Remove low quality from the end, specify minimum quality required to keep a base. <br>
-SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required. <br>
-MINLEN: Removes reads that falls below the specified minimum length. <br>
More information: [Trimmomatic Manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) <br>

**FastQC**<br>
Quality control on all sequences: trimmed DNA and both untrimmed and trimmed RNA. Outputs .html for evaluation of the sequences. <br>
More information: [FastQC Manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) <br>

**MultiQC**<br>
To ease the evaluation of all FastQC outputs, MultiQC was applied to collect the .html files into one collective .html, where all the FastQC outputs were included. <br>
More information: [MultiQC Manual](https://github.com/ewels/MultiQC) <br>

**Megahit**<br>
NGS assembling of trimmed DNA metagenomes. <br>
Applied parameters: --k-min 65 --k-max 105 --k-step 10 --kmin-1pass -1. <br>
-k-min: Minimum k-mer size. <br>
-k-max: Maximum k-mer size. <br>
-k-step: Increment of k-mer size per iteration <br>
-kmin-1pass: Adjust for low sequence depth, use 1pass mode. <br>
More information: [Megahit Manual](https://github.com/voutcn/megahit)<br>

**MetaQuast**<br>
Quality assesment tool to evaluate metagenome assemblies. Produces Icarus for interactive visualisation. <br>
For D1 found one species: Synechococcus with 1369 final contigs. <br>
See metquast_report.html for more results. <br>
More information: [MetaQuast Manual](http://quast.sourceforge.net/docs/manual.html) <br>

**BWA**<br>
S for sam input and b for bam output. <br>
samtools view -S -b <br>

**MetaBat**<br>
For metagenome binning, which automatically identifies genome bins. <br>
Includes parameters: -t 2 -v<br>
-t: <br>
-v: <br>
More information: [MetaBat Manual](https://bitbucket.org/berkeleylab/metabat/wiki/Home)


