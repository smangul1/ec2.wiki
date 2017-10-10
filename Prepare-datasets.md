# WGS-real GIB

```
/u/home/s/serghei/project/EC_survey/GIB/raw_NA12878_HG001_v2

```

raw data from NA12878_HG001
List of files is saved into
table.txt
from here

```
https://github.com/genome-in-a-bottle/giab_data_indexes/blob/master/NA12878/sequence.index.NA12878_Illumina300X_wgs_09252015
```

# Select 10 samples

```
sort -R table.txt >table_10_samples.txt
awk '{print $1}' table_10_samples.txt >download.txt 
awk '{print $3}' table_10_samples.txt >>download.txt 
```
Some files have the same name. For example:

```
-rw-r--r-- 1 serghei eeskin 550977682 Oct 10 00:46 U5c_CCGTCC_L001_R2_005.fastq.gz.1
-rw-r--r-- 1 serghei eeskin 161629524 Oct 10 00:41 U5c_CCGTCC_L001_R2_007.fastq.gz
```

However, they are different:

```
grep U5c_CCGTCC_L001_R1_005 download.txt 
ftp://ftp-trace.ncbi.nih.gov/giab/ftp/data/NA12878/NIST_NA12878_HG001_HiSeq_300x/131223_D00360_007_BH88WKADXX/Project_RM8398/Sample_U5c/U5c_CCGTCC_L001_R1_005.fastq.gz
ftp://ftp-trace.ncbi.nih.gov/giab/ftp/data/NA12878/NIST_NA12878_HG001_HiSeq_300x/140313_D00360_0014_AH8GGVADXX/Project_RM8398/Sample_U5c/U5c_CCGTCC_L001_R1_005.fastq.gz

```

Rename files with the same name 

```
while read line;do sample=$(echo $line | awk -F "." '{print $1}'); number=$(echo $line | awk -F "." '{print $4}'); echo $sample,$number; mv $line ${sample}_${number}.fastq.gz;done<samples.txt
```


# WGS-sim

# ImmunoSeq-real
# ImmunoSeq-sim
# WGS viral real
