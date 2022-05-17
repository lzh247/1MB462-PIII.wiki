The data from this project has been managed in linux-run UPPMAX, and specific data has been synchronized with git to upload to GitHub. The data has been stored in directories separated by the function of the data. Bash scripts has been stored in one directory that has been continuously updated to git. The original input data of the DNA and RNA has been soft linked to a data directory. This prevents the directory and parent directories from being filled up. The slurm outputs of interest have been saved in a separate slurm directory. Finally, the analysis results have been saved in appropriate directories based on the software used. However, as some softwares produced data too big for my personal directory, the later results of the pipeline was sored in the shared nobackup directory. The structure of this directory resembles my private directory. <br>

An example path to retrieve a specific script: _/home/lihu6475/1MB462-PIII/scripts/1a_trim_RNA.sh_ <br>
An example path to retrieve an analysis output in my private directory: _/home/lihu6475/1MB462-PIII/analyses/1_quality_control/multiqc_report.html_ <br>
An example path to retrieve an analysis output in the shared directory: _/proj/genomeanalysis2022/nobackup/work/lihu6475/6_extra_analyses/metaphlan/metagenome_profile.txt_ <br>



-1MB462-PIII<br>
--analyses<br>
---1_quality_control<br>
---2_assembly_evaluation<br>
----D1_metaquast_out<br>
----D3_metaquast_out<br>
----D1_megahit_output<br>
----D3_megahit_output<br>
---3_binning_evaluation <br>
----binning_with_depth<br>
--data<br>
---DNA_trimmed<br>
---RNA_trimmed<br>
---RNA_untrimmed<br>
--scripts<br>
---1a_trim_RNA.sh<br>
---1b_fastqc_quality_control.sh<br>
---1c_multiqc_gather_fastqcs.sh<br>
---2a_megahit_assembly.sh<br>
---2b_metaquast_evaluation.sh<br>
---3a_metabat_binning.sh<br>