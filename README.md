# building-references

gencode.v50.annotation.gtf was downloaded with `wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/gencode.v50.annotation.gtf.gz`

GRCh38.primary_assembly.genome.fa.gz was downloaded with `wget ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/GRCh38.primary_assembly.genome.fa.gz`

Make TSS files for GENCODE v50
```
python3 scripts/gtf2tss.py --attribute gene_name gencode.v50.annotation.gtf > tss/gencode_v50/hg38.gene-name.tss.bed
python3 scripts/gtf2tss.py --score 0 --attribute gene_name gencode.v50.annotation.gtf > tss/gencode_v50/hg38.gene-name.score0.tss.bed
```

