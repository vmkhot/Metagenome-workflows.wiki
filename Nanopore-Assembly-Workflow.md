# Quality Control
Nanopore does it's own QC for the reads. Ignore the failed reads. fast5 format has additional information about the sequenced reads

The "sequencing summary" file has information about each sequence and also has mean qscore: quality score

```bash
#Concatenate all your "pass" reads into one giant fastq file
cat *.fastq > ../../../../../trial_BR_assembly_VK/200214_BR_Refill_pass.fastq
```

Porechop 0.2.41 with default settings used for adapter trimming. can be used on barcoded reads for demultiplexing (separating based on barcodes) and adapter trimming. Porechop is no longer supported

```bash
#for porechop help
python3 /gpfs/ebg_data/programs/nanopore/Porechop/porechop-runner.py -h
```

```bash
#to run porechop
nohup python3 /gpfs/ebg_data/programs/nanopore/Porechop/porechop-runner.py -i 200214_BR_pass_catall.fastq -o 200214_BR_pass_catall.trimmed.fastq -t 8&
```