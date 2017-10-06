# WGS real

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