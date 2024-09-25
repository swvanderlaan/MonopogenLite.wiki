We created a number of utility scripts for `MonopogenLite` listed below. The function of each is described on a separate page. 

* [x] `variant_ref_create.sh` -- create the necessary reference for the phasing-step in `MonopogenLite`, and the reference list for `cellsnp`.
* [x] `compare_vcf2ref.py` -- to compare a given VCF-file to a common reference VCF-file and list the non-overlapping variants.
* [x] `variant_ref_checker.py` -- apply `bcftools stat` to calculate statistics on the newly generated reference file (including plotting).
* [x] `makediploidmalesX.py` -- make haploid males diploid, or reverse male diploid genotypes to haploid on chromosome X in a given VCF-file.