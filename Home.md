

```
./paleomix_summary2tsv.sh -t 1 /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/ | tr "(" "_" | tr -d ")" | grep -v "PDOM2022NLD0070M\|PDOM2022NLD0079M" | grep -v "Crotone\|FR0\|Guglionesi\|KAZ\|Lesina\|PDOM\|PD\|PI" | tail -n +2 | awk 'BEGIN {OFS="\t"; print "Sample_ID\tlib_type\tseq_reads_pairs\tseq_retained_reads\tseq_retained_nts\tseq_retained_length\thits_raw_HouseSparrow\thits_raw_frac_HouseSparrow\thits_clonality_HouseSparrow\thits_unique_HouseSparrow\thits_unique_frac_HouseSparrow\thits_coverage_HouseSparrow\thits_length_HouseSparrow\thits_raw_TreeSparrow\thits_raw_frac_TreeSparrow\thits_clonality_TreeSparrow\thits_unique_TreeSparrow\thits_unique_frac_TreeSparrow\thits_coverage_TreeSparrow\thits_length_TreeSparrow"} {print}' > TreeSparrow--Stats.txt
```

```
~/Scripts/paleomix_summary2tsv.sh -t 1 /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/OUT/ | tr -d "#" | sed 's/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/2; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/3; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/4; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/5; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/6; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/7; s/HouseSparrow_18-11-14_Masked/TreeSparrow_PacBio_V2/8' | tr "(" "_" | tr -d ")" | grep -v "PDOM2022NLD0070M\|PDOM2022NLD0079M" | grep -v "Crotone\|FR0\|Guglionesi\|KAZ\|Lesina\|PDOM\|PD\|PI" > TreeSparrow--Stats.txt
```


##### Runs ANGSD:

```
N_IND=`cat /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.BAMlist | wc -l`
/cluster/home/georgep/Scripts/wrapper_angsd.sh -debug 2 -nThreads 52 -ref /cluster/projects/nn9244k/sparrow/ref/house_sparrow_genome_assembly-18-11-14_masked.fasta -bam /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.BAMlist -rf /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/NLSparrow_SNPCalling/AuxiliaryFiles/passer_domesticus_YYY_1.CHRGreaterThan500Kb_ANGSD.bed -remove_bads 1 -uniqueOnly 1 -baq 1 -C 50 -minMapQ 20 -minQ 20 -MinMaf 0.015 -SNP_pval 1e-6 -minInd $((N_IND*90/100)) -geno_minDepth 3 -postCutoff 0.95 -doCounts 1 -GL 1 -doGlf 2 -doMajorMinor 1 -doMaf 1 -doPost 2 -doGeno 3 -dumpCounts 2 -out /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics
````

##### Filters `.beagle` file for `Autosomes` chromosomes:

```
zgrep -v "chrZ" /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.beagle.gz | pigz -p 2 > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.OnlyAutosomes.beagle.gz
```

##### Runs PCA:

```
/cluster/home/georgep/Software/PCAone/PCAone \
--beagle /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.OnlyAutosomes.beagle.gz \
--pcangsd --svd 0 --threads 52 --verbose --out /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/PCA/TreeSparrowGenomics.OnlyAutosomes
```

```
awk '{split($0,a,"/"); print a[10]}' /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/TreeSparrowGenomics.BAMlist | awk '{split($0,b,"."); print b[1]}' > /cluster/projects/nn9244k/sparrow/Pacheco/NLSparrow/Processing/PCA/TreeSparrowGenomics.labels
```




