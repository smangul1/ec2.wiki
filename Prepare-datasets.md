# WGS-real

```
/u/home/s/serghei/project/1000G/ec_10
while read line; do echo "samtools view -b -T GRCh38_full_analysis_set_plus_decoy_hla.fa ${line}.cram | samtools view -uf64 - | samtools bam2fq - | gzip>${line}_1.fastq.gz">run_${line}_1.sh;done<samples_cram.txt

while read line; do echo "samtools view -b -T GRCh38_full_analysis_set_plus_decoy_hla.fa ${line}.cram | samtools view -uf128 - | samtools bam2fq - | gzip>${line}_1.fastq.gz">run_${line}_2.sh;done<samples_cram.txt




```


/u/home/s/serghei/project/1000G/ec_10_v2
- Convert crams to bam and bam to fastq

```
/u/home/s/serghei/project/1000G/ec_10
qsub -cwd -V -N HG03792_1 -l h_data=16G,time=24:00:00 run1.sh 
Your job 826719 ("HG03792_1") has been submitted
[serghei@login4 ec_10]$ qsub -cwd -V -N HG03792_2 -l h_data=16G,time=24:00:00 run2.sh 
Your job 826722 ("HG03792_2") has been submitted
```

- convert from cram to bam. cram to fastq doesn't work
```
samtools view -b -T GRCh38_full_analysis_set_plus_decoy_hla.fa HG03792.alt_bwamem_GRCh38DH.20150718.ITU.low_coverage.cram >HG03792.alt_bwamem_GRCh38DH.20150718.ITU.low_coverage.bam
```

```
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa.fai


while read line;do echo "samtools view -uf64 ${line}.cram  | samtools bam2fq -  >${line}_1.fastq">run_${line}_1.sh;done<samples_cram.txt 

while read line;do echo "samtools view -uf128 ${line}.cram  | samtools bam2fq - >${line}_2.fastq">run_${line}_2.sh;done<samples_cram.txt 
```

Randomly select 10 samples from 1000G

Extract information about population 

```
while read line; do grep $line WGS_table2.txt | awk '{print $1"\t"$4}';done<~/project/1000G/ec_10/samples.txt
```

Prepare downloading scripts. One per sample. 

```
 while read line;do sample=$(echo $line | awk '{print $1}'); pop=$(echo $line | awk '{print $2}');echo "wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000_genomes_project/data/${pop}/${sample}/alignment/${sample}.alt_bwamem_GRCh38DH.20150718.${pop}.low_coverage.cram">run_${sample}.sh;done<samples_population.txt
```

```
/u/home/s/serghei/project/1000G/ec_10 16G
/u/home/s/serghei/project/1000G/ec_10/new - 8G
```

# WGS-sim

# ImmunoSeq-real
# ImmunoSeq-sim
# WGS viral real
