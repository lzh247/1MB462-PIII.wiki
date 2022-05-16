This page includes the results of the analyses, and the interpretation of the results, together with answers to the questions in the manual. <br><br>


### Trimming of RNA with _Trimmomatic_<br>
Trimming raw RNA sequence reads to remove adapters and low quality portions of the sequences. The low quality portions can be a result of imperfect sequencing technologies, where the quality is reduced closer to the ends of the reads. <br>
The applied parameters and their meaning: _threads 5 -phred33 and LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36_. <br>
* threads: Number of threads. <br>
* phred33: Base quality encoding. <br>
* LEADING: Remove low quality from the beginning of the sequence by specifying the minimum quality required to keep a base. If the quality is below the base will be skipped. <br>
* TRAILING: Remove low quality from the end of the sequence by specifying the minimum quality required to keep a base. <br>
* SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required. <br>
* MINLEN: Removes reads that falls below the specified minimum length. <br> 
The parameters are retrieved from the Trimmomatic Manual for Paired End reads. For more information: [Trimmomatic Manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) <br><br>

To think about:<br>
1. _How many reads have been discarded after trimming?<br>_
For D1 there were originally ((638 804 + 735 623) / 2 = 687 213.5). After trimming, there were ((490 454 + 546 467) / 2 = 518 460.5). This means that 24.2 % was removed. <br>
2. _How can this affect your future analyses and results?<br>_
Trimming removes low sequencing quality bases, as detected with the ASCII scores in the fastq-files. Trimming may also remove adapter sequences; however, this is not critical in this step, as these regions will not align to the references further down the pipeline. When trimming, it is important to keep in mind that discarding a large number of reads can lead to an incomplete transcriptome, thus one has to find a balance between removing low quality bases and not removing too much data. <br>
3. _How is the quality of your data after trimming?<br>_
The evaluation with FastQC shows that the mean quality scores of the sequences have increased, with an increase in phred score from >20 (indicating a precision of base calling to 99%) to >30 (precision of 99.9% - in other words 1 per 1000 may be faulty). In FastQC, a phred value >30 is the green area and considered acceptable. <br>
4. _What do the LEADING, TRAILING and SLIDINGWINDOW options do?<br>_
Please see above.<br><br>


### Quality control with FastQC and MultiQC<br>
Quality control on all sequences: trimmed DNA and both untrimmed and trimmed RNA. Outputs .html for evaluation of the sequences, and these have been collected to one collective html of all sequence controls. For more information: [FastQC Manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC Manual](https://github.com/ewels/MultiQC)<br>

To think about: <br>
1. _What is the structure of a FASTQ file?<br>_
The _fastq _file includes a label beginning with @ in the first line, the sequence in the second (and subsequent) line(s), followed by the q-score which is based on ASCII characters. <br>
2. _How is the quality of the data stored in the FASTQ files? How are paired reads identified?_ <br>
The data quality is stored as a q-score, where for example a q-score of 5 has the ASCII code 38, which translates to the symbol &. Each ASCII character represents a different phred score. Paired reads are identified by R1 and R2 fastq files.<br>
3. _How is the quality of your data?_ <br>
Overall, the quality is acceptable. The Mean quality scores lie between a phred score of 30 and 40. All sequences have a single distribution for the Per sequence quality score in the FastQC report. From Sequence duplication level it is shown that all sequences have primarily one copy of each read, some reads have two copies, and a few reads have more than 10 copies. This constitutes a diverse library. Note that GC quality checks are irrelevant as this study is metagenomic, and the GC content cannot be averaged over all species to give an insightful output. <br>
4. _What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?_<br>
Adapters (which is a necessity of Illumina) might be a quality issue if they are still present after trimming, however, as these will not align to the reference in subsequent steps, this should not be a problem. Further, PCR primers may confuse subsequent assemblers. Moreover, the sequence quality is lower towards the end of the read due to accumulation of errors during the sequencing cycles when nucleotides are incorporated. <br>


**MultiQC**<br>
To ease the evaluation of all FastQC outputs, MultiQC was applied to collect the .html files into one collective .html, where all the FastQC outputs were included. <br>
More information: [MultiQC Manual](https://github.com/ewels/MultiQC) <br>
FastQC mean quality score: Drop at the end of the read. In the beginning you mask away instead of remove, so that you do not remove high quality data. do not need to remove adapters as they will not align to the reference. 
Per sequence quality score: Average by each read. You wan to see a single distribution. Do not want subset of reads with lower quality. 
Per tile sequence quality: Position on the sequencing flow cell. You want to see a blue cell, this is good quality. In pairs as they are on opposite sides in the flowcell. 
Per sequence GC content: Indication of contamination when broad peaks. True for bimodial. Sharp peaks: rRNA contamination from highly expressed. Bimodal may also be biological. You may also have a gene that is highly expressed that you do not want to filter away. 
FastQC Sequence duplication levels: Duplications of reads. most have 2 copies, some have more. red line is de duplicated. for a diverse library, you want lines shifted to the right. 
Overrepresented sequences: Match to reference. May get adapter sequences as hits. 
adapter content: Based on kmers and library of kmers of known adapters. read two will run into read one at 5' end. 



**Megahit**<br>
NGS assembling of trimmed DNA metagenomes. <br>
Applied parameters: --k-min 65 --k-max 105 --k-step 10 --kmin-1pass -1. <br>
-k-min: Minimum k-mer size. <br>
-k-max: Maximum k-mer size. <br>
-k-step: Increment of k-mer size per iteration <br>
-kmin-1pass: Adjust for low sequence depth, use 1pass mode. <br>
More information: [Megahit Manual](https://github.com/voutcn/megahit)<br>

To think about:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
From the paper I expected x contigs. By applying <br>
grep -o '>' final.contigs.fa | wc -l <br>
I found 161 952. 
- What is the difference between a ‘contig’ and a ‘unitig’?<br>
Contig: Set of reads, consists of unitigs. <br>
Unitig: High confidence contig. <br>
- What is the difference between a ‘contig’ and a ‘scaffold’?
Contigs compose scaffolds. 
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
A k-mer is a nucleotide sequence of a certain length. For a smaller k-mer the resolution will theoretically be higher. A bigger k-mer can be used to align sequences. 
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
Can you see any other letter apart from AGTC in your assembly? If so, what are
those?



**MetaQuast**<br>
Quality assesment tool to evaluate metagenome assemblies. Produces Icarus for interactive visualisation. <br>
For D1 found one species: Synechococcus with 1369 final contigs. <br>
See metquast_report.html for more results. <br>
More information: [MetaQuast Manual](http://quast.sourceforge.net/docs/manual.html) <br>

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?


**BWA**<br>
S for sam input and b for bam output. <br>
samtools view -S -b <br>
To think about:
- What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

To think about (samtools):
- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the
fastq quality?
- How are these variantes distributed along the genome?

**MetaBat**<br>
For metagenome binning, which automatically identifies genome bins. <br>
Includes parameters: -t 2 -v<br>
-t: <br>
-v: <br>
More information: [MetaBat Manual](https://bitbucket.org/berkeleylab/metabat/wiki/Home)

To think about:
- Metabat uses information about the contig coverage and tetranucleotide frequency
to classify contigs into bins. What are they? Why are they suitable features to use?
- Check how many contigs you have in your metagenome assembly. And look at
how many contigs are in your bins.
- Do the numbers add up? Is this expected? What does it mean?


**CheckM**<br>
Does this.<br>
Parameters.<br>


To think about:
- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
- What is the difference between the estimates of “contamination” and
“heterogeneity”?
- How precise are the taxonomic ID’s you initially got?
- Is it useful to have a rough ID of your assembled genome? Why?

**Prokka**<br>
**Eggnoggmapper**<br>
To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?


**Phylophlan**<br>
To think about:
- How precise are the taxonomic ID’s you got?
- How could you improve them?
- What are the implications of erroneous IDs to the analyses?
1, 9, 12: Streptomyces griseoaurantiacus, bacterium from marine sediment
2: bifidobacterium lactis, bacterium in digestive tract
3, 5, 8, 10: cenarchaeum symbiosum, archea psychrophil of marine swamps
6: nitrosopumilus maritimus, archea seawater
4, 7: Aciduliprofundum boonei, archea from acidic hypothermal vents 
11: methylocella palustris, bacterium oxidising methane

**htseq**<br>
To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?


