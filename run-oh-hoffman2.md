
# Where

```
/u/home/g/gshabane/scratch/t1
```

# How

```
ls *1.fastq | awk -F ".1.fastq" '{print $1 }' >../samples.txt
while read line; do echo "/u/home/s/serghei/project/code/ec2/wrappers/run.bless.sh /u/home/g/gshabane/scratch/t1/data/${line}.1.fastq /u/home/g/gshabane/scratch/t1/data/${line}.2.fastq $PWD/${line} 19">run_${line}.sh;done<samples.txt 
```

```
RUN.SH
for tool in bless coral pollux sga;
do
while read line; do echo "/u/home/s/serghei/project/code/ec2/wrappers/run.${tool}.sh /u/home/g/gshabane/scratch/t1/data/${line}.1.fastq /u/home/g/gshabane/scratch/t1/data/${line}.2.fastq $PWD/${line}_${tool}/ 19">run_${line}_${tool}.sh;done<samples.txt
done


for tool in bfc fiona lighter musket reckoner;
do
while read line; do echo "/u/home/s/serghei/project/code/ec2/wrappers/run.${tool}.sh /u/home/g/gshabane/scratch/t1/data/${line}.1.fastq /u/home/g/gshabane/scratch/t1/data/${line}.2.fastq $PWD/${line}_${tool}/ 19 3000000000">run_${line}_${tool}.sh;done<samples.txt
done
```