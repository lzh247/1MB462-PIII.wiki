This page includes the descriptions of the different softwares, the results of the analyses together with answers to the questions in the manual. Please see [5 Biological Interpretation and Concluding Remarks](https://github.com/lzh247/1MB462-PIII/wiki/5-Biological-Interpretation-and-Concluding-Remarks) for evaluation of the analyses performed. <br><br>

***

### Trimming of RNA with _Trimmomatic_<br>
Trimming raw RNA sequence reads (from Illumina fastq-files) to remove adapters and low quality portions of the sequences. The low quality portions can be a result of imperfect sequencing technologies, where the quality is reduced closer to the ends of the reads. The applied parameters and their meaning: _threads 5 -phred33 and LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36_. The parameters are retrieved from the Trimmomatic Manual for Paired End reads. For more information: [Trimmomatic Manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
* threads: Number of threads. <br>
* phred33: Base quality encoding. <br>
* LEADING: Remove low quality from the beginning of the sequence by specifying the minimum quality required to keep a base. If the quality is below the base will be skipped. <br>
* TRAILING: Remove low quality from the end of the sequence by specifying the minimum quality required to keep a base. <br>
* SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required. <br>
* MINLEN: Removes reads that falls below the specified minimum length. <br> <br>

To think about:<br>
1. _How many reads have been discarded after trimming?<br>_
For D1 there were originally ((638 804 + 735 623) / 2 = 687 213.5). These numbers are retrieved from the FastQC results, and are averaged due to the pair end sequencing. After trimming, there were ((490 454 + 546 467) / 2 = 518 460.5). This means that 24.2% of the reads were removed. <br>
For D3 there were originally ((481 113 + 731 927) / 2 = 606 520.0). After trimming, there were ((352 238 + 410 939) / 2) = 381 588.5). This means that 37.1% of the reads were removed. <br>
2. _How can this affect your future analyses and results?<br>_
Trimming removes low sequencing quality bases, as detected with the ASCII scores in the fastq-files. Trimming may also remove adapter sequences; however, this is not critical in this step, as these regions will not align to the references further down the pipeline and will therefore not corrupt the results. However, if performing de novo assembly, it is crucial to remove the adapter sequences. When trimming, it is important to keep in mind that discarding a large number of reads can lead to an incomplete transcriptome, thus one has to find a balance between removing low quality bases and not removing too much data. <br>
3. _How is the quality of your data after trimming?<br>_
The evaluation with FastQC shows that Mean quality scores of the sequences have increased (See image below), with an increase in phred score from >20 (indicating a precision of base calling to 99%) to >30 (precision of 99.9% - in other words 1 per 1000 nucleotides may be faulty). In FastQC, a phred value >30 is the green area and considered acceptable. <br>
4. _What do the LEADING, TRAILING and SLIDINGWINDOW options do?<br>_
Please see the description above.<br><br>

***

### Quality control with _FastQC_ and _MultiQC_<br>
Quality control of short reads from high throughput sequencing pipelines, here on all sequences: trimmed DNA and both untrimmed and trimmed RNA. Outputs .html for evaluation of the sequences, and these have been collected to one collective html of all sequence controls. For more information: [FastQC Manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC Manual](https://github.com/ewels/MultiQC).<br><br>

To think about: <br>
1. _What is the structure of a FASTQ file?<br>_
The fastq file is structured to include specific details in specific lines. The first line includes a label of the sequence beginning with the symbol @, the sequence is included in the second (and subsequent) line(s), followed by the q-score which is based on ASCII characters. <br>
2. _How is the quality of the data stored in the FASTQ files? How are paired reads identified?_ <br>
The data quality is stored as a q-score, where for example a q-score of 5 has the ASCII code 38, which translates to the symbol &. Each ASCII character represents a different phred score. Paired reads are identified by R1 and R2 fastq files.<br>
3. _How is the quality of your data?_ <br>
Overall, the quality is acceptable. The Mean quality scores (see image below) lie between a phred score of 30 and 40 (Note that the red lines are the RNA sequences before trimming). All sequences have a single distribution for the Per sequence quality score in the FastQC report. From Sequence duplication level (see image below) it is shown that all sequences have primarily one copy of each read, some reads have two copies, and a few reads have more than 10 copies. This constitutes a diverse library. Note that GC quality checks are irrelevant as this study is metagenomic, and the GC content cannot be averaged over all species to give an insightful output. <br>
![image](https://user-images.githubusercontent.com/92080423/168617768-767bdb3f-31e8-48b4-8a31-de6e502dfc60.png)
![image](https://user-images.githubusercontent.com/92080423/168617792-5f9177d0-e7fa-4c64-99c1-2bbacf3154e2.png)
4. _What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?_<br>
Adapters (which is a necessity of Illumina) might be a quality issue if they are still present after trimming, however, as these will not align to the reference in subsequent steps, this should not be a problem. Further, PCR primers may confuse subsequent assemblers. Moreover, the sequence quality is lower towards the end of the read due to accumulation of errors during the sequencing cycles when nucleotides are incorporated. <br><br>

***

### Assemble DNA to contigs with _Megahit_<br>
NGS assembling of trimmed DNA metagenomes. Applicable for large and complex data, as true for metagenomic analyses. For more information: [Megahit Manual](https://github.com/voutcn/megahit).The applied parameters and their meaning: _--k-min 65 --k-max 105 --k-step 10 --kmin-1pass -1._ <br>
* k-min: Minimum k-mer size accepted. <br>
* k-max: Maximum k-mer size accepted. <br>
* k-step: Increment of k-mer size per iteration. <br>
* kmin-1pass: To adjust for low sequence depth. <br><br>

To think about:
1. _What information can you get from the plots and reports given by the assembler (if you get any)?_<br>
For this analysis no plots nor reports were obtained. The results were given as fasta-files including final contigs. <br>
2. _What intermediate steps generate informative output about the assembly?_<br>
Files with intermediate contigs are produced during the assembly. These are using different k-mer lengths as part of the procedure, before the results are collected to the final output. <br>
3. _How many contigs do you expect? How many do you obtain?_<br>
The article of which these analyses are based does not include the number of contigs, therefore it is difficult to argue for an expectation. However, from this Megahit run it is obtained 89 614 contigs for D1 (SRR4342129) and 88 130 contigs for D3 (SRR4342133). <br>
4. _What is the difference between a ‘contig’ and a ‘unitig’?<br>_
A contig is a set of sequencing reads that overlap to a continuous region. A unitig is a special high confidence contig. For a contig to be classified as a unitig it has to be fully consistent with all present data (including reads, overlaps and constraints), and there should not be any alternative compositions.  <br>
5. _What is the difference between a ‘contig’ and a ‘scaffold’?_<br>
Contigs compose scaffolds. A scaffold is a collection of continuous contigs, however gaps may be included. <br>
6. _What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?_<br>
A k-mer is a nucleotide sequence of a certain length, and the term is applied to evaluate the quality of sequence reads. For a smaller k-mer the resolution will theoretically be higher, as lower k-mers are more likely to overlap. This was originally good for the creation of de bruijn graphs (today outdated). A bigger k-mer can be used to align more complete sequences, as high are less likely to overlap, however the construction of the genome will be easier when the puzzle bricks are more specific (longer). It is worth to keep in mind however, that large k-mers utilise more data and space. <br>
7. _Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_<br>
This step is relevant for assembly with de bruijn as it is sensitive to error. This step will reduce computational time. However, Megahit is a next generation assembler which does not apply read-correction. <br>
8. _How different do different assemblers perform for the same data?_<br>
There will be differences due to different algorithms. It is encouraged to choose an assembler based on the data one has - as it takes longer to assemble shorter reads, and therefore if one has longer reads one can reduce the computation time by choosing an appropriate algorithm. <br>
9. _Can you see any other letter apart from AGTC in your assembly? If so, what are those?_<br>
Scanning through the output there are no other letters detected. Not even when searching for for example "R" and "N" either. <br><br>

***

### Evaluate the assembly with _MetaQuast_<br>
A quality assessment tool to evaluate metagenome assemblies. Includes genome statistics with and without references, and accepts multiple assemblies. For more information: [MetaQuast Manual](http://quast.sourceforge.net/docs/manual.html) <br><br>

To think about:
1. _What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)_<br>
N50 statistics define assembly quality in terms of contiguity: meaning overlapping sequences. The value is the sequence length of the shortest contig at 50% of total genome length. This will show how fragmented the assembly is. However, this value is not informative in metagenomic studies, as assemblers are expected to be fragmented. N90 is the length of the shortest contig at 90% of the total genome length. Even though these measures are not applicable to metagenomic studied, N50 is in general the most useful in other genomic studies. 
2. _How does your assembly compare with the reference assembly? What can have caused the differences?_<br>
No reference assembly was used in this metagenomic study. However, differences are expected if different algorithm with different parameters are applied.
3. _Why do you think your assembly is better/worse than the public one?_<br>
Again, this question is not relevant for these analyses. 
4. _When running MetaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?_<br>
The MetaQuast tool creates a reference list of bacteria and archaea, and eukaryotes will therefore not be mapped back to the genomes in the reference list. Further, novel pieces will not map back to any genomes as they do not have a reference sequence. This is particularly true for this study as the aim was to sequence uncultivated bacterial lineages of the dead zone. If the aim of a study is to detect prokaryotes with references, then one would expect a good assembly, and a bad one would be problematic. However, this is not the case with these analyses. <br><br>

***

### Map reads to contigs with _BWA_, and find depth<br>
BWA allows for mapping of low-divergent sequences against a reference genome, as long as they do not contain an exon-intron structure. This can be applied to find the depth of the assemblies, which will further be applied to the binning analyses. Answers to the bwa question from the manual are found  further down this page, under _Map RNA reads to DNA contigs with BWA and samtools_. <br> <br>

***

### Binning of DNA with _MetaBat_ (with and without depth)<br>
For metagenome binning, which automatically identifies genome bins, by integration of empirical probabilistic distances of genome abundances and tetranucleotide frequency. For more information: [MetaBat Manual](https://bitbucket.org/berkeleylab/metabat/wiki/Home). Binning was performed on the assemblies with and without depth file. The number of bins without the depth parameter included were 12 and 21 for D1 and D3 respectively, and 17 and 30 for D1 and D3 when depth was included. <br><br>

To think about:
1. _Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?_<br>
The tetranucleotide frequency is a frequency based on tetranucleotides, which are k-mers of length 4. Specific microorganisms have specific tetranucleotide biases, and can therefore be clustered based on this value. Further, the contig coverage is the number of times a sequence is present in a specific contig, and this information is useful as one expects sequences from the same organisms to be represented equally in the assembly. 
2. _Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up? Is this expected? What does it mean?_<br>
As already noted, there are 89 614 contigs for D1 (SRR4342129) and 88 130 contigs for D3 (SRR4342133) in the metagenome assembly. The number of contigs that have been binned are 3 963 and 7 214 respectively. The reason for fewer contigs in the bins compared to the assembly is due to shorter contigs will be ignored with binning. <br><br>

***

### Evaluate the binning with _CheckM_<br>
Evaluates the MetaBat binning output by assessing the quality of (meta) genomes. Creates a table with information on completeness, contamination and strain heterogeneity among other values. For more information: [CheckM Manual](https://github.com/Ecogenomics/CheckM/wiki).<br><br>

To think about:
1. _How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and_
_contamination of your genomes?_<br>
CheckM places the organisms on a phylogenetic tree based on predictions, retrieves the genes that are present in that clade, and looks for those genes in the contigs. Here, completeness is the fraction of expected genes that are actually found in the sample bin. Contamination is based on the number of single copy genes that are present more than once. For metagenomic data, the chances for detecting contamination is high. See the following tables for the results of this analysis.  <br>
![image](https://user-images.githubusercontent.com/92080423/169266664-a432dbcd-9713-40c3-b534-acbe82f700fc.png)
![image](https://user-images.githubusercontent.com/92080423/169266750-caf92e89-6660-4fdf-b66e-c71ed42b5bc6.png)

2. _What is the difference between the estimates of “contamination” and “heterogeneity”?_<br>
Contamination results from the presence of contigs from species that are more divergent, whereas heterogeneity results from the presence of contigs from multiple strains. If there are no multiple copies, the contig is classified with heterogeneity. <br>
3. _How precise are the taxonomic ID’s you initially got?_<br>
Most of the bins were classified only to domain (bacteria and archea), some to the phyla Euryarchaeota and Proteobacteria, and there was one order of Actinomycetales and one class of Gammaproteobacteria. <br>
4. _Is it useful to have a rough ID of your assembled genome? Why?_<br>
It is in general good to have an idea of what organisms are included in a sample and a study, as it allows to segregate the data and handle it more specifically. This could potentially allow for faster analysis where less data is required. <br><br>

***

### Phylogenetic reconstruction with _PhyloPhlan_<br>
This tools allows for an identification of the organisms present in the dead zone sample from the Gulf of Mexico, by reconstructing accurate phylogenetic trees based on whole-genome sequence information. PhyloPhlan includes microbial genome characterisation and phylogenetic analysis. For more information: [PhyloPhlan Manual](https://github.com/biobakery/phylophlan). The resulting images below are yellow for D1 and green for D3, as presented with the application of [FigTree](https://github.com/rambaut/figtree). <br>
![image](https://user-images.githubusercontent.com/92080423/168996260-038a6541-b6b9-48d8-ba36-191df1ba83b3.png)
![image](https://user-images.githubusercontent.com/92080423/168996431-017a6d81-0c7b-482a-8a0d-256e1d4eeee7.png)

To think about:
1. _How precise are the taxonomic ID’s you got?_<br>
Two bins were classified to genus, and a few bins were classified to family, order and class. Six bins form sample D1 were not classified, and 16 bins of sample D3 were not classified. See the table below, where green background indicates high confidence, orange is medium, and yellow is low confidence. <br>
![image](https://user-images.githubusercontent.com/92080423/169266955-c068ac62-f24a-4bae-a89d-d7f0c11a0b71.png)
![image](https://user-images.githubusercontent.com/92080423/169267027-beb44333-eb2d-48ab-85ab-3653ea6222d0.png)

2. _How could you improve them?_<br>
To improve the IDs different softwares with different databases would be required. From this, a consensus could be created with the data from the different databases. 
3. _What are the implications of erroneous IDs to the analyses?_<br>
Wrong references may compromise further studies as there may be sequences in the data that are not in the references, and they will therefore not be detected. Further, if an analysis requires taxonomic information of a sequence, and this information is faulty, the issues will propagate down the pipeline. <br><br>

***

### Structural annotation with _Prokka_ and functional annotation with _Eggnoggmapper_<br>
Prokka is a tool that combines both structural and functional annotation by predicting and identifying genetic elements encoded in the prokaryote and archaea genomes. Eggnoggmapper is a tool for functional annotation of already predicted sequences, and the tool works both for genes and proteins. For more information: [Prokka ](https://github.com/tseemann/prokka) and [Egnoggmapper Manual](https://github.com/eggnogdb/eggnog-mapper). <br><br>
To think about:
1. _What types of features are detected by the software? Which ones are more reliable a priori?_<br>
The features detected by Prokka and presented in the output tables are number of contigs, bases, CDS, rRNA, tRNA, rmRNA in addition to hypothetical proteins. The most reliable result are the RNA results, as these are conserved structures among organisms, and therefore it is easier to train algorithms like HMM to recognize them. Eggnoggmapper results includes among other features the E-value of hits, in addition to hypothetical proteins. 
2. _How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?_<br>
See the table below for the features detected in the contigs, here showing a representation by the 10 first bins of the D1 sample. In the paper which this analysis was based on there is no mention of the number of features detected, so no comparison can be performed. 
![image](https://user-images.githubusercontent.com/92080423/169045716-4e7f557e-8131-4825-a101-9fd26deb6c0f.png)
3. _Why is it more difficult to do the functional annotation in eukaryotic genomes?_<br>
Eukaryotes have genomes that are more complex than prokaryotes. Prokaryotic genomes have a high gene density, whereas this is not true for eukaryotes. Eukaryotes have a high composition of repetitive regions, in addition to intron interspaced between exons. This allows for alternative splicing and the possibility of several proteins from the same genomic region. Further, not all exons have a start codon, thus the prediction algorithm needs to be more refined to recognise a gene. Finally, eukaryotic genomes include additional features that could confuse an algorithm, including enhancers and promoter regions. 
4. _How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?_<br>
Please see the table above. The term "hypothetical protein" is given if Prokka does not have a functional annotation of a predicted protein sequence in its database. One way to handle this problem would be to use a second software with another database, where the sequence hopefully is recognised and annotated. The number of hypothetical proteins detected in Eggnoggmapper: <br>
_The number of hypothetical proteins detected by Eggnoggmapper for the first 10 bins of the D1 sample: 1, 0, 2, 1, 0, 0, 2, 0, 1, 2._ <br>
5. _How can you evaluate the quality of the obtained functional annotation?_<br>
The quality could be evaluated by comparing the results to the results of the original paper, or to the reference genomes. However, as there are no reference genomes for this metagenome study, this is not applicable. Instead, it would be possible to compare the result to another annotation software with another database, and see if the results correspond. 
6. _How comparable are the results obtained from two different structural annotation softwares?_<br>
This analysis is focused only one software and therefore cannot directly do a comparison, but in general the results from two different softwares could theoretically be different if the databases and algorithms differ. The comparison that is possible is between the number of hypothetical proteins detected by Prokka and Eggnoggmapper, where there is a great variation. Where Prokka detects multitudes of hypothetical proteins, Eggnoggmapper detects only a few, if any. This can be explained by the softwares using different databases. Please see the question on hypothtical proteins for the difference in numbers. <br><br> 

***

### Map RNA reads to DNA contigs with _BWA_ and _samtools_<br>
As already mentioned: BWA allows for mapping of low-divergent sequences against a reference genome, as long as they do not contain an exon-intron structure. Samtools is applied for post-mapping analyses, and includes manipulation of alignments in the SAM format, including sorting, merging, indexing and generating alignments in a per-position format. However, as files in the SAM format are heavy, the process will include binary SAM files: BAM files.<br><br>

To think about (BWA):
1. _What percentage of your reads map back to your contigs? Why do you think that is?_<br>
The percentages can be found in the table below, which includes data from the first 10 bins of the D1 sample. As seen, the percentages are low, which is expected for metagenomic analyses. One reason for this could be the presence of RNA from other oganisms than what determines the bins. Further, this analysis includes only a part of the original data.
![image](https://user-images.githubusercontent.com/92080423/169269926-483d11a6-b111-45cb-ae4d-840b77be0d2b.png)

2. _What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?_<br>
In eukaryotes the genetic regions of the genome includes not only exons but also introns. This means that a predicted genetic sequence may not translate to one continous amino acid sequence, as the exons are intersperced with introns. This may lead to mRNA reads not mapping properly back to the genes in the chromosome. On the other hand, prokaryotes do not have introns and therefore this problem will not arise. 
3. _What percentage of reads map to genes?_<br>
The percentages are presented in the table below, showing the first 10 bins of the D1 sample.
![image](https://user-images.githubusercontent.com/92080423/169274020-6019c48e-b22d-42d4-8790-6287522618ba.png)

4. _How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?_<br>
Most reads, as indicated by the low percentages in the above table, do not map to genes. This is expected for metagenome data. This can be explained by the procedure: Here reads from transcriptomic data are being mapped to one bin at a time, meaning data from all organisms present are tried to be mapped back to one bin of only one "organism". Further, the bins are not complete. <br>

5. _What do you interpret from your read coverage differences across the genome?_<br>
Read coverage differences across the genome may be a result of different factors, for example different expression levels across the genome or the number of bins. 
6. _Do you see big differences between replicates?_<br>
There is only one replicate per sample in this analysis. <br><br>

### Read RNA coverage with _samtools_<br>
To think about (samtools):
1. _What is the structure of a SAM file, and how does it relate to a BAM file?_<br>
The SAM file (Sequence Alignment Map) stores aligned sequences in a specific format. The text is tab-delimited, and includes sections that are mandatory (11 in total), and sections that are optional, like the header section. The BAM file is a binary SAM file, which compresses the information to binary values which requires less memory to store. 
2. _What is the structure of vcf and bcf files?_<br>
The vcf file (Variant Call Format) stores variant data of a sequence, for example information on SNPs. This file may include a header and information on meta data, in addition to the variant data. A bcf file is a binary vcf file. 
3. _How many SNPs and INDELs do you get?_<br>
This study does not focus on the SNPs and indels, as the study is metagenomic and the aim is to determine the organisms present. Therefore there is no data on SNPs nor indels. 
4. _How is the quality of those variants?_<br>
Cannot be assessed. 
5. _What is the difference between the variant quality, the mapping quality and the fastq quality?_<br>
Cannot be assessed. 
6. _How are these variantes distributed along the genome?_<br>
Cannot be assessed. <br><br>

***

### Differential expression with _htseq_<br>
To think about:
1. _What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?_<br>
Please see the figures below. From the graphs, it is observed that only a few genes are expressed, and of the expressed genes they are only present in low copy numbers. The number of counts that would indicate that a gene is expressed depends on the nature of the gene. A housekeeping gene would be expected to have a high expression continuously, whereas this will not be true for a low expression gene that has to be triggered for expression. 
![image](https://user-images.githubusercontent.com/92080423/169053040-2354d5bd-6253-4153-b1a2-14b43d76a49d.png)
![image](https://user-images.githubusercontent.com/92080423/169053148-7a4ab045-181b-4110-9332-28053f132be7.png)


2. _In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts_?<br>
An analysis on differential expression requires samples from different conditions to compare the expression levels between these. In this analysis, only two samples are included (D1 and D3), which have been collected at the same time. We cannot know the effect of the conditions on the expression level from this data only. Moreover, due to the low gene count, the statistical power of an analysis would be weak. 
<br>

***

### Microbial profiling with _Metaphlan_<br>
This analysis will give the relative abundances of viruses, bacteria and archea based on clade-specific marker genes identified from refrence genomes. This allows for unambigous taxonomic assignments and estimation of the relative abundance of organisms. For more information: [MetaPhlan Manual](https://github.com/biobakery/MetaPhlAn). <br>

This analysis resulted in a relative abundance of viruses: 54.11%, bacteria: 34.63%, and archaea: 11.26% in this sample from the dead zone. The viruses were all unclassified, the bacteria were further classified into 25.05% cyanobacteria and 9.58% proteobacteria, and the archaea were classified into 6.36% Candidatus_Heimdallarchaeota and 4.90% Thaumarchaeota. See the below table for a summary, including examples of species detected by the Metaphlan tool, with percentages given after each name. 
![image](https://user-images.githubusercontent.com/92080423/168995023-1abea295-1165-433a-b40e-9c66a0144fbd.png)




