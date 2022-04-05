Here goes something. 

Trimming<br>
Trimming to remove adapters and low quality portions of the sequences, as a result of imperfect sequencing technologies. <br>
Trimming with -threads 5 -phred33 and LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36. <br>
-threads: Number of threads. <br>
-phred33: Base quality encoding. <br>
-LEADING: Remove low quality from the beginning, specify minimum quality required to keep a base. <br>
-TRAILING: Remove low quality from the end, specify minimum quality required to keep a base. <br>
-SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required. <br>
-MINLEN: Removes reads that falls below the specified minimum length. 

FastQC<br>
Here I did
<br>

MultiQC<br>
