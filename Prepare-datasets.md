
# Note: for internal use. Prepare version to be public use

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

## Select 100 samples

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


Randomly select 1x,2x,4x,8x,16x,32x

```
while read line; do suffix=$(echo $line | awk '{print $2}'); n=$(echo $line | awk '{print $1}'); echo $n,$suffix; echo "zcat ../raw_fastq_gz/*R1* | head -n $n | gzip >GIB_NA12878_HG001_${suffix}X_R1.fastq.gz">run_${suffix}_1.sh; echo "zcat ../raw_fastq_gz/*R2* | head -n $n | gzip >GIB_NA12878_HG001_${suffix}X_R2.fastq.gz">run_${suffix}_2.sh;done<nLines.txt 
/u/home/s/serghei/project/EC_survey/GIB/GIB_cov

nLines.txt :
40000000        1
80000000        2
160000000       4
320000000       8
640000000       16
1280000000      32

```



# WGS-sim

rename 

```
ls | awk -F "." '{print $1}' | sort | uniq >samples.txt
while read line;do mv ${line}.1.fastq t1_${line}_R1.fastq;done<samples.txt
while read line;do mv ${line}.2.fastq t1_${line}_R2.fastq;done<samples.txt


while read line;do mv ${line}.1.fastq t3_${line}_R1.fastq;done<samples.txt
while read line;do mv ${line}.2.fastq t3_${line}_R2.fastq;done<samples.txt
```

```
ls | awk -F "." '{print $1}' | sort | uniq >samples.txt
```

# RepSeq-real

```
for f in *; do mv $f RepSeq_real_$f;done
```

# RepSeq-sim

```
ls  | grep sim>dir.txt
while read line; do mv ${line}/input_1.fastq ${line}_R1.fastq;done<dir.txt 
while read line; do mv ${line}/input_2.fastq ${line}_R2.fastq;done<dir.txt
```

# WGS viral real
