Reads quality control: **FastQC**<br>
Check the quality of short reads from high throughput sequencing pipelines.<br>

Reads Preprocessing: **Trimmomatic**<br>
Trim and crop Illumina (FASTQ) data as well as remove adapters.<br>
Notes: Will perform the different filtering steps in the same order as specified on the command line. In this case the order of the settings is important!<br>

Metagenome assembly: **Megahit**<br>
Assembler  designed for large and complex metagenomics NGS reads.<br>
Notes: Use “--kmin-1pass” to reduce memory usage or it will crash in UPPMAX. <br>

Assembly evaluation: **QUAST**<br>
Evaluates how good a newly generated genome assembly is. Can work both with and without a reference genome, and accepts multiple assemblies.<br><br>

Binning: **Metabat**<br>
Integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency.<br>

Binning evaluation: **CheckM**<br>
Tools for assessing the quality of (meta) genomes.<br>
Notes:To be able to run CheckM you will first have to create a copy of the database that CheckM uses, run module help CheckM/1.1.3 on UPPMAX for how to do this. If running the “lineage_wf” analysis, use 4 cores and the flag “--reduced_tree”, otherwise the analysis will crash from lack of memory. We recommend that you use a batch script to run this analysis. CheckM will complain if the input files have a dot “.” in their names (as Metabat output files do!). So make sure to rename Metabat output bin names before running checkM on them.<br>

Annotation: **Prokka**<br>
Combines both structural and functional annotation by predicting and identifying genetic elements encoded in the prokaryotic genome.<br>
Note: Be aware if you are annotating Archaea, since the default for Prokka is bacterial annotation. Check the “kingdom” option.<br>

Annotation: **EggNOGmapper**<br> 
Tool for fast functional annotation of already predicted sequences (works both for genes and proteins).<br>
Note: There is a bug in the online version and does not retrieve the best hit when searching with Diamond. Choose HMM instead of Diamond to get this
information.<br>

Sequence homology?<br>

Phylogenetic placement: **Phylophlan**<br>
Reconstructing highly accurate and resolved phylogenetic trees based on whole-genome sequence information.<br>
Notes: You have to install Phylophlan in your home in UPPMAX. Use the following commands to downloading and uncompressing it: See manual. Phylophlan has to be run from the installation folder. Create a project folder in the "input" folder containing all protein sequences you want to analyse. Needs modules python, biopython, FastTree, muscle, usearch/5.2.32.<br>

Mapping: **BWA**<br>
Mapping low-divergent sequences against a reference genome, as long as they do not contain an exon-intron structure.<br>

Post-mapping analyses: **SAMtools**<br>
Manipulating alignments in the SAM format, including sorting, merging, indexing and generating alignments in a per-position format.<br>
Notes: Alignment files in SAM format are extremely heavy, so generating BAM files is strongly recommended. In the process of obtaining a position-sorted final alignment, it is easy to generate several intermediate and dispensable files of large sizes. To avoid this, make sure that you pipe all your SAMtools inputs and outputs in one command to obtain directly a sorted BAM output file when you align your reads against an assembly.<br><br>

Visualisation of the genomes: **IGV**<br>
Interactive exploration of large, integrated genomic datasets useful to analyse different data types (short and long reads and genomic annotation).<br>
Notes: If you want to work with IGV locally (recommended) you need to download it from their website (you need to register first). When you look at the different tracks, keep an eye on the scale since this could be misleading. The scale is shown in the top-left corner of each track between square brackets (e.g [0-2394]). You can change the scale of a track to improve the visualization of it by right clicking on the track and ticking on
“Autoscale”. You can also select several tracks (for example all mRNA data) and set the same scale for all of them, by right clicking on the selected tracks and “Group Autoscale”. In this way you could have different scales for different types of data (e.g. one for the mRNA data and one for the ChiP-seq data).
