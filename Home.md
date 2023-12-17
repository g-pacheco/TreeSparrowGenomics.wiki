##### Runs ANGSD:

```
N_IND=`cat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.BAMlist -rf /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AuxiliaryFiles/passer_domesticus_YYY_1.CHRGreaterThan500Kb_ANGSD.bed -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 20 -minQ 20 -MinMaf 0.015 -SNP_pval 1e-6 -minInd $((N_IND*90/100)) -geno_minDepth 3 -postCutoff 0.95 -doCounts 1 -GL 1 -doGlf 2 -doMajorMinor 1 -doMaf 1 -doPost 2 -doGeno 3 -dumpCounts 2 -out /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics
````

##### Filters `.beagle` file for `Autosomes` chromosomes:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlyAutosomes.list - | pigz -p 2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.OnlyAutosomes.beagle.gz
```

##### Filters `.beagle` file for `Sexual` chromosomes:

```
zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.beagle.gz | awk 'NR==FNR{x[$1]++} NR!=FNR && (FNR == 1 || x[$1]){print}' /cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlySexual.list - | pigz -p 2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.OnlySexual.beagle.gz
```

zcat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.beagle.gz | awk 'NR==FNR{patterns[$1]++} NR!=FNR && (FNR == 1 || match($1, pattern)){print}' pattern_file=/cluster/work/users/georgep/NLSparrow_Auxiliary/house_sparrow_genome_assembly-18-11-14_masked.OnlySexual.list - | pigz -p 2 > cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.OnlySexual.beagle.gz