We created a number of utility scripts for `MonopogenLite` listed below. The function and use of each is described below in detail. 

* [x] `variant_ref_create.sh` -- create the necessary reference for the phasing-step in `MonopogenLite`, and the reference list for `cellsnp`.
* [x] `submit_makediploidmalesX.sh` -- make haploid males diploid, or reverse male diploid genotypes to haploid on chromosome X in a given VCF-file. Controls `makediploidmalesX.py`.
* [x] `submit_variant_ref_checker.sh` -- apply `bcftools stat` to calculate statistics on the newly generated reference file (including plotting). Controls `variant_ref_checker.py`. 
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

## Make diploid chrX - `submit_makediploidmalesX.sh`
Make haploid males diploid, or reverse male diploid genotypes to haploid on chromosome X in a given VCF-file. 

### Key Features
- **VCF Chunking and Processing**: The script splits the VCF file for chromosome X into specified regions or "chunks," then processes each chunk in a separate SLURM job.
- **SLURM Job Array**: It uses SLURM arrays to parallelize the processing of multiple chunks. Jobs are configured to run on either CPU or GPU partitions and can specify CPU, memory, and GPU resources.
- **Chunk Management and Concatenation**: Each processed chunk is concatenated into a final VCF file, which is then indexed for further use.
- **Version Control and Logging**: It includes options for verbose and debug modes, logs the progress, and retains information about changes and reverse operations.

### SLURM Usage and Dependencies
- **SLURM Directives**: Customizable job parameters like CPUs, memory, and runtime. It also includes an `--account` option for specific SLURM accounts and `--partition` to choose between CPU and GPU partitions.
- **Modules and Environment**: It uses a `mamba` environment for MonopogenLite, with Python, `bcftools`, and `tabix` as core dependencies for VCF processing.

### How to Use
1. **Arguments**:
   - `--input` and `--output`: Required paths to the input and output VCF files.
   - `--chunk-size`: Specifies the number of chunks (default is 100).
   - `--changes` and `--reverse`: Paths to optional gzipped files for tracking changes.
   - Additional options include resource allocation (`--cpus`, `--tasks`, `--mem`, etc.), `--dry-run` for testing, and verbosity options.

2. **Submission**:
   - Run `bash submit_makediploidmalesX.sh --input <input.vcf.gz> --output <output.vcf.gz> [additional flags]`.
   - The script first checks required files and directories, then splits the VCF into chunks.
   - It submits the chunk-processing job array, followed by a concatenation job dependent on the completion of the array.

### Example Command:
```
bash submit_makediploidmalesX.sh --input sample.vcf.gz --output processed_sample.vcf.gz --chunk-size 50 --partition gpu --account research_group --verbose
```

## Check reference - `submit_variant_ref_checker.sh`
Apply `bcftools stat` to calculate statistics on the newly generated reference file (including plotting).

### Key Features
- **Chromosome-based Validation**: Processes each chromosome independently, utilizing a SLURM job array for efficient handling of large VCF files.
- **Argument Customization**: Users can specify SLURM job configurations such as CPUs, memory, and job duration, with options for a `--partition` flag for CPU or GPU usage and `--chr` for chromosome targeting.
- **Debug and Dry-run Modes**: Includes `--dry-run` for testing without submission and `--debug` for detailed logs, supporting efficient troubleshooting.

### SLURM Usage and Dependencies
- **SLURM Options**: Flexible settings for SLURM job parameters like partition, job name, CPUs, memory, and email notifications.
- **Environment Setup**: Requires a `mamba` environment, MonopogenLite directory, and Python (with `variant_ref_checker.py`) for VCF processing.

### How to Use
1. **Required Arguments**:
   - `--input` specifies the path to the VCF file.
   - `--mpg-dir` specifies the directory containing MonopogenLite.

2. **Optional Arguments**:
   - Custom settings for SLURM resources (`--partition`, `--cpus`, `--mem`, etc.), verbosity, debug, and dry-run mode.

3. **Submission**:
   - Run the script as `bash variant_ref_checker.sh --input /path/to/input.vcf.gz --mpg-dir /path/to/MonopogenLite`.
   - The script submits a job array, creating a separate job for each chromosome, and validates each chromosome VCF file using `variant_ref_checker.py`.

### Example Command:
```
bash submit_variant_ref_checker.sh --input sample.vcf.gz --mpg-dir /path/to/MonopogenLite --partition cpu --cpus 4 --mem 16G --dry-run
```

## Compare VCF with reference - `compare_vcf2ref.py`
Compare a given VCF-file to a common reference VCF-file and list the non-overlapping variants.

The **CompareVCFs** Python script is designed to compare variants between two VCF files—an input VCF and a reference VCF—to identify overlapping and non-overlapping variants. This tool is particularly useful in genomic research for identifying unique variants in large datasets.

### Key Features
- **Variant Comparison**: The script compares variants in the input VCF against those in the reference VCF and identifies both overlapping and unique variants.
- **Automatic Indexing**: It checks if VCF files are indexed, and if not, it indexes them using `bcftools index`.
- **Output Management**: The non-overlapping variants are written to a new VCF file with headers, compressed, and indexed for further use.
- **Detailed Logging**: It supports verbose and debug modes, providing insights into each step of the process, including logging total counts of variants found.

### Dependencies and Setup
- **Libraries**: Requires `pysam` for VCF file handling and `argparse` for argument parsing. External tools like `bcftools`, `bgzip`, and `tabix` are used for indexing and compression.
- **Environment**: Can be run in any Python environment with the necessary libraries, typically within a genomic data processing environment where `bcftools` is available.

### Usage
1. **Arguments**:
   - `--input-vcf` (`-i`): Path to the input VCF file (required).
   - `--reference-vcf` (`-r`): Path to the reference VCF file (required).
   - `--verbose` (`-v`): Enables verbose output.
   - `--debug` (`-d`): Enables detailed debug output.

2. **Example Command**:
   ```
   python compare_vcf2ref.py --input-vcf input.vcf.gz --reference-vcf reference.vcf.gz --verbose
   ```
   This command will compare the input and reference VCFs, logging the process in verbose mode.

3. **Output**:
   - The non-overlapping variants are saved in a compressed, indexed VCF file with `.non_overlapping_variants.vcf.gz` appended to the input filename, located in the same directory as the input file.



