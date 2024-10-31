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

## `variant_ref_create.sh`

This bash script, named **Variant Reference Creator**, automates the process of downloading, filtering, normalizing, and annotating VCF files from the 1000 Genomes Project for chromosomes 1-22 and X. It is designed to create a variant reference panel focusing on bi-allelic SNPs above a specified allele frequency (AF) threshold, while processing each chromosome independently. The script operates in a SLURM-based high-performance computing environment and uses `bcftools` to manipulate and process VCF files.

### Key Features
- **Automated VCF Downloading**: The script retrieves VCF files for chromosomes 1-22 and X from the 1000 Genomes Project. By default it is downloading GRCh38 (a.k.a. hg38 or b38), however, it can easily be adapted for b37 (hg19).
- **Filtering and Annotation**: It applies allele frequency filtering, retains only bi-allelic SNPs, and dynamically incorporates allele frequency field names in the output.
- **Multi-step Processing**:
  - **Normalization**: Normalizes and indexes filtered VCF files.
  - **Annotation**: Updates VCF IDs for consistency.
  - **Subsetting for CellSNP**: Creates a subset of variants compatible with cellSNP applications.
- **Concatenation**: Combines individual chromosome VCF files into a single reference VCF file for easy reference panel usage.

### Dependencies and Setup
- **Environment**: Requires `mamba` for activating the Monopogen environment, `bcftools` for VCF manipulation, and `refgenie` for obtaining reference genome paths.
- **SLURM Configuration**: Supports custom SLURM configurations, including partition choice, memory, CPU allocation, and mail notifications.

### Usage
1. **Arguments**:
   - `--resource-dir`: Directory to store downloaded and processed files (required).
   - `--af-field`: Specifies the allele frequency field (e.g., AF, AF_EUR).
   - `--af`: Allele frequency threshold for filtering (default 0.0005).
   - `--variant-type`: Filter by variant type (default is "snp").
   - `--partition`: SLURM partition for job allocation (default "cpu").
   - `--verbose`: Enables detailed output for logging.

2. **Example Command**:
   ```
   bash variant_reference_creator.sh --resource-dir /path/to/resources --af-field AF --af 0.01 --partition gpu --verbose
   ```
   This command will download, filter, normalize, and annotate the VCF files with an allele frequency threshold of 1%, utilizing the GPU partition on SLURM.

3. **Output**:
   - Filtered, annotated, and concatenated VCF file stored in the specified resource directory.

## `submit_makediploidmalesX.sh`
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

## `submit_variant_ref_checker.sh`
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

## `compare_vcf2ref.py`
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



