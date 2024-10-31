We created a number of utility scripts for `MonopogenLite` listed below. The function and use of each is described below in detail. 

* [x] `variant_ref_create.sh` -- create the necessary reference for the phasing-step in `MonopogenLite`, and the reference list for `cellsnp`.
* [x] `makediploidmalesX.py` -- make haploid males diploid, or reverse male diploid genotypes to haploid on chromosome X in a given VCF-file.
* [x] `variant_ref_checker.py` -- apply `bcftools stat` to calculate statistics on the newly generated reference file (including plotting).
* [x] `compare_vcf2ref.py` -- to compare a given VCF-file to a common reference VCF-file and list the non-overlapping variants.

## Environment and packages

For these scripts some additional packages are needed. You'll have to install these first in the `monopogen` environment you created for `MonopogenLite`. 

```
mamba install matplotlib cmcrameri pysam 
```

## Variant Reference Creator - `variant_ref_create.sh`

This bash script, named **Variant Reference Creator**, automates the process of downloading, filtering, normalizing, and annotating VCF files from the 1000 Genomes Project for chromosomes 1-22 and X. It is designed to create a variant reference panel focusing on bi-allelic SNPs. The script operates in a SLURM-based high-performance computing environment and uses `bcftools` to manipulate and process VCF files.

### Key Features
**Variant Reference Creator** has a number of key features.

* _Allele Frequency (AF) Filtering:_ The script allows users to specify an allele frequency threshold (`--af`, default: `0.0005`) and the AF field to use (`--af-field`) with possible options `AF`, `AF_EUR`, `AF_EAS`, `AF_SAS`, `AF_AMR`, or `AF_AFR`.
* _Chromosome Processing:_ The script processes each chromosome (1-22 and X) in parallel using a SLURM job array.
* _Homozygous Variant Removal for Chromosome X:_ The script handles chromosome X differently by not filtering homozygous calls (0 or 1).
* _Dynamic File Naming:_ The output filenames dynamically include the AF field and AF threshold in scientific notation.

### SLURM Integration
Multiple SLURM jobs are submitted to handle the following tasks.

* _Download_: Downloads phased high-coverage VCF files for chromosomes 1-22 and X.
* _Filter_: Filters VCFs to retain only bi-allelic SNPs with AF above the specified threshold.
* _Normalize_: Normalizes the filtered VCF files to remove duplicates and fix reference mismatches.
* _Annotate_: Annotates VCF files to update or create variant IDs.
* _Subset_ for `cellsnp`: Subsets the VCF to prepare it for `cellsnp`.
* _Concatenate_: Concatenates the individual chromosome VCFs into a single file.


### Usage
The script accepts several command-line arguments.

* `--resource-dir`: Specifies the directory for input and output files.
* `--af-field`: Specifies the allele frequency field to use (default: `AF`).
* `--af`: Specifies the allele frequency threshold (default: `0.0005`).
* `--variant-type`: Specifies the variant type filter (default: `snp`).
* `--verbose`: Enables verbose output.

### Dependencies
Monopogen Environment: The script requires the `monopogen` environment to be activated, which includes `bcftools` and other dependencies. Please review the installation instructions to create the `monopogen` environment.

### How to use it
Execute the following command to download, filter, normalize, and annotate the VCF files, keeping variants with an allele frequency greater than 0.1% in the European population.

```
./variant_reference_creator.sh --resource-dir /path/to/resources --af 0.001 --af-field AF_EUR --variant-type snp --verbose
```

## Make diploid chrX - `makediploidmalesX.py`
Make haploid males diploid, or reverse male diploid genotypes to haploid on chromosome X in a given VCF-file.

## Check reference - `variant_ref_checker.py`
Apply `bcftools stat` to calculate statistics on the newly generated reference file (including plotting).

## Compare VCF with reference - `compare_vcf2ref.py`
compare a given VCF-file to a common reference VCF-file and list the non-overlapping variants


