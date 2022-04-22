Paper III: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico "Dead Zones"
---


### WEEK 1<br>
Trimming RNA with **Trimmomatic** (_15 minutes, 2 cores_). Needed 15 minutes <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.fastq_<br>
Quality control of untrimmed and trimmed DNA and RNA with **fastqc** (_20 minutes, 1 core_). Needed 20 minutes <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.html_<br>
Assembled quality control with **MultiQC** (_Command line_).<br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.html_<br>
DNA assembly with **Megahit** (_6 hours, 2 cores_). Needed 6 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.fa_<br>

### WEEK 2<br>
DNA assembly evaluation with **MetaQuast** (_45 minutes, 2 cores_). Needed 2 hours<br>
&ensp;&ensp;&ensp;&ensp;Input: _.fa_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.html_<br>
Map trimmed DNA reads to Megahit contigs with **BWA** (_8 hours, 2 cores_). Needed 6 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.bam_ and _depth.txt_<br>
Binning with **Metabat** (_30 minutes, 2 cores_). Needed 20 minutes <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fa_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.fa_<br>

### WEEK 3<br>
Bin evaluation with **CheckM** (_2 hours, 2 cores_). Needed 15 minutes <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fa_<br>
&ensp;&ensp;&ensp;&ensp;Output: <br>
Mapping RNA to bins with **BWA** (_6 hours, 2 cores_) and **samtools**?.<br>
&ensp;&ensp;&ensp;&ensp;Input: _.fasta/fastq_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.sam_<br>

### WEEK 4<br>
Read coverage with **samtools**?<br>
RNA annotation with **Prokka** (_1 hour, 2 cores_) and **EggNOGmapper** (_1 hour, 1 core_).<br>
&ensp;&ensp;&ensp;&ensp;Input: _.fasta_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.gff_<br>

### WEEK 5<br>
Phylogenetic placement with **PhyloPhlan** (_6 hours, 2 cores_).<br>
Extra analyses? <br>

### WEEK 6<br>
Final evaluation.<br>
Answer questions. <br>
Prepare presentation. <br>
Complete the report. <br>
