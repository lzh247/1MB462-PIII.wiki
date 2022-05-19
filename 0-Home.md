Welcome to the 1MB462-PIII wiki!

Paper III: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico "Dead Zones"
---



### Aim<br>
The aim of this course project is to learn how to analyse metagenomic and metatranscriptomic data. To accomplish this, metagenomic data from [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://journals.asm.org/doi/10.1128/mBio.01017-17) by Thrash et al (2017), will be applied to determine the different bacterioplankton lineages present in the Northern Gulf of Mexico's "Dead Zone", and their metabolic roles, analysing transcriptomic data.<br><br>

The [Project Plan can be found here](https://github.com/lzh247/1MB462-PIII/wiki/Project-Plan). 

***

### Short overview of the project
Metagenomic data from two samples (D1 and D3) collected from the Gulf of Mexico "Dead Zone", with both DNA and RNA, are included in this project. The goal is to identify the organisms and their function. To do so, the following steps and scripts were applied: <br>
1. Trimming of RNA sample. The DNA sample was already trimmed before included in this project. See script **1a**. 
2. Quality control of the sample sequences (DNA and RNA, trimmed and untrimmed). See scripts **1b** and **1c**.
3. Assembly of the sequences to contigs, and evaluation of the assemblies. See scripts **2a** and **2b**. 
4. Binning of the contigs, and evaluation of the binning. This step was performed twice, first without specifying the depth of the assemblies, then again with the depth information included from mapping of the DNA sequences to the bins. See scripts **3a**, **3b**, **3c**, **3d** and **3e**.
5. Reconstruction of the phylogeny and creation of phylogenetic tree. See script **3f**.
6. Annotation of the sequence, both structural and functional. See scripts **4a** and **4b**.
7. Mapping of the RNA sequences to the bins and retrieval of resulting statistics. See scripts **5a** and **5b**. 
8. Detection of differential expression. See script **5c**.
9. Plotting of the counts distribution. See Python script **5d**
10. Profiling of microbial community in the samples. See script **6a**.<br><br>

The results are presented in [4 Results](https://github.com/lzh247/1MB462-PIII/wiki/4-Results), and the evaluation in [5 Biological Interpretation and Concluding Remarks](https://github.com/lzh247/1MB462-PIII/wiki/5-Biological-Interpretation-and-Concluding-Remarks). 

***

### Deadlines<br>
_24.03_ Introduction seminar<br>
_29.03_ Project plan<br>
_08.04_ Check-in meeting with TA<br>
_13.05_ Check-in meeting with TA<br>
_18.05_ Submit project on Github _- extended with one day_<br>
_18.05_ Submit slides for oral presentation _- extended with one day_<br>
_24.05_ Oral presentation<br>