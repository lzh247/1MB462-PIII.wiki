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
&ensp;&ensp;&ensp;&ensp;Output: _.faa_ and _.gff_ <br>
Mapping RNA to bins and read coverage with **BWA, samtools** and **MetaBat** (_6 hours, 2 cores_). Needed 5 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fasta_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.bam_<br>

### WEEK 4<br>
RNA annotation with **Prokka** (_10 hours, 2 cores_) and **EggNOGmapper** (_100 hours, 2 cores_). Needed 2 and 48 hours respectively <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fa_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.fasta_ and _.gff_<br>

### WEEK 5<br>
Phylogenetic placement with **PhyloPhlan** (_50 hours, 2 cores_). Needed 2 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fa_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.nwk_ and _.txt_<br>
RNA read coverage with **samtools** (_10 hours, 4 cores_). Needed 30 minutes <br>
&ensp;&ensp;&ensp;&ensp;Input: _.bam_<br>
&ensp;&ensp;&ensp;&ensp;Output: <br>
Differential expression with **htseq** (_10 hours, 2 cores_). Needed 5 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.gff_ and _.bam_<br>
&ensp;&ensp;&ensp;&ensp;Output: _.counts_<br>
Microbial profiling with **MetaPhlAn** (_24 hours, 2 cores_). Needed 2 hours <br>
&ensp;&ensp;&ensp;&ensp;Input: _.fastq.gz_ <br>
&ensp;&ensp;&ensp;&ensp;Output: _.txt_<br>

### WEEK 6<br>
Fix everything that is not working last minute? <br>
Final evaluation.<br>
Answer questions. <br>
Prepare presentation. <br>
Complete the report. <br>
