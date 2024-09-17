Welcome to the `MonopogenLite` wiki!

This is a fork of the original [`MonopogenLite`](https://github.com/KChen-lab/Monopogen) which works with python (3.7+), and `samtools`, `vcftools`, and `bcftools`, as well as in the context of `Rocky8` (Linux) and macOS Sequoia with [`brew`](https://brew.sh). 

`MonopogenLite` was forked from `Monopogen` and edited as such to accommodate the work in [**MetaPlaq**](https://chanzuckerberg.com/science/programs-resources/cell-science/data-insights/metaplaq-integrative-single-cell-meta-analysis-for-atherosclerosis/). In **MetaPlaq** we meta-analyzed 140+ samples with single-cell RNA and ATAC sequencing data which have varying degrees of sequencing quality and depth. The main focus is on genetic ancestry inference and _cis_-acting expression quantitative trait loci (eQTL). Thus, `MonopogenLite` is a light-version of `Monopogen` and only includes the germline calling and phasing of single-nucleotide variants (SNVs) from single-cell sequencing data. It has a few improvements:

* [x] works with the newest versions of `bcftools`, `samtools`, `vcftools`, and `htslib`
* [x] works with the version 4.1 of `beagle` which still includes the `gl=` option
* [x] works with `python 3.9+`
* [x] reproducible workflow to include a genome reference through [`refgenie`](http://refgenie.databio.org/en/latest/) 
* [x] reproducible workflow to include 1000G phase 3 high-coverage b38 data including 3,202 individuals
* [x] streamline code 
* [x] added `--debug` and `--version` flags
* [x] removed hard-coding of `--platform-library`; now works with _smartseq2_ and _celseq2_, aside of _10x_ data
* [x] removed hard-coding of `--nthreads` for the phasing step executed through `beagle`
* [x] improved handling of per-sample or per-cell SNV calling and phasing
* [x] added script to prepare outputs for TOPMed imputation
* [x] code improved to only calls bi-allelic SNVs, no structural, INDELs or multi-allelic variants are called
* [ ] added handling of chromosome X - Issue to tackle: "To ensure proper ploidy of male samples in the phased panel, we converted “0|1”, “1|0”, and “1|1” GTs into a haploid representation (i.e. “1”) in nonPAR regions of chrX in males in the new (v2) version of the chrX VCF." We need to somehow filter out those haploid representations from the nonPAR region - in other words ignore the nonPAR region (for now). 

## Installation

### macOS

When you use macOS you can use [`brew`](https://brew.sh) to install missing packages. 

Here, we make sure to have `gzip` through `brew`.

```
brew install gzip
```


### Rocky8

You probably have no admin rights on a HPC, so nothing to report here.



### Step 1: install R

**On Rocky8**


```
cd /path_to_software
mkdir -v R-4.4.1 # (currently the latest version)
mkdir -v tmp
cd /tmp
wget http://cran-mirror.cs.uu.nl/src/base/R-3/R-4.4.1.tar.gz
tar -zxvf R-4.4.1.tar.gz
cd R-4.4.1
./configure --prefix=/path_to_software/R-4.4.1 --enable-java=no
make
make install
```

**On macOS Sequoia with `brew`**

Make sure to get the binary version of `r` instead of building it from sources - these prevents a lot of [issues](https://stackoverflow.com/questions/51289395/installing-packages-in-r-by-using-binary-instead-of-source-files-how-to-change) down the road.

```
brew install --cask r
```


**Installation R packages**

Next, install some R packages:

```
install.packages("e1071")
install.packages("ggplot2")
install.packages("data.table")
```

### Step 2: create monopogen environment

We have `mambaforge3` installed on our cluster (and macOS Sequoia), so:

First, we create an environment.

```
mamba create --name monopogen python=3.9
```

Next, we activate it.

```
mamba activate monopogen 
```

Now, we're ready to install some packages.

```
mamba install openjdk">=1.8.0" pandas">=1.2.3" numpy">1.19.5" scipy">=1.6.3" pillow">=8.2.0"
```

We need `pysam` too:

```
pip install pysam">=0.16.0"
```

We also want `samtools` and `bcftools`. 

> Note: `Monopogen` was written based on these specific versions of `samtools==1.2` and `bcftools==1.8`. As there is a difference in flags between `samtools` 1.2 and the current version (1.20), we will use these specific versions so as not to cause problems downstream. `MonopogenLite.py` was adapted to work with these specific versions in the near future. 
> Disadvantage of using these older versions:
> * `index` is not implemented in `samtools v1.2` (`amtools-htslib-API: bam_index_build2() not yet implemented`)
> * other functions and speed improvements

```
mamba install bioconda::samtools bioconda::bcftools bioconda::vcftools
```

Lastly, we make sure to get `tabix` and `bgzip` which are part of [`htslib`](http://www.htslib.org/download/).


```
mamba install bioconda::htslib
```

For the imputation and phasing we will require `BEAGLE v4.1+` which can be downloaded [here](http://faculty.washington.edu/browning/beagle/beagle.html). Here we create a folder to put `BEAGLE` into, and download [version 5.4](http://faculty.washington.edu/browning/beagle/beagle.html).

```
mkdir -v path/to/beagle
cd path/to/beagle
wget http://faculty.washington.edu/browning/beagle/beagle.06Aug24.a91.jar
cd ../
chmod -Rv a+rwx beagle
```

Next, we symlink it to the apps directory.

```
cd path/to/Monopogen
ln -sv path/to/beagle/beagle.06Aug24.a91.jar apps/beagle.jar
```


### Step 3: references

Lastly, `MonopogenLite` uses the human reference to map the sequence to and 1000G to infer known variants. 


#### Step 3a: refgenie

To make the management of the reference more generic we make use of [`refgenie`](http://refgenie.databio.org/en/latest/). 

Let's install `refgenie` as per instructions detailed [here](http://refgenie.databio.org/en/latest/install/). 

```
pip install refgenie
```

See if your install worked by calling `refgenie -h` on the command line. If the refgenie executable in not in your `$PATH`, append this to your `.bashrc` or `.profile` on Linux (or `.bash_profile` on macOS):

```
export PATH=~/.local/bin:$PATH
```

**Initial configuration**

If you're using `refgenie` for the first time you'll need to initialize your _genome_folder_ and _configuration file_. Just select a folder where you want your genome assets to live, and then try:

```
refgenie init -c /path/to/genome_folder/genome_config.yaml
```

The `refgenie` commands all require knowing where this genome config file (`genome_config.yaml`) is. You can pass it on the command line all the time (using the `-c` parameter), but this gets old. An alternative is to set up the `$REFGENIE` environment variable like so:

```
export REFGENIE=/path/to/genome_config.yaml
```

`Refgenie` will automatically use the config file in this environmental variable if it exists. Add this to your `.bashr`c or `.profile` if you want it to persist for future command-line sessions. 

```
export REFGENIE=/path/to/genome_config.yaml
```

You can always specify `-c` if you want to override the value in the `$REFGENIE` variable on an ad-hoc basis.

**Listing assets**
Now you can use the `refgenie list` command to show local assets (which will be empty at first) or the `listr` command to show available remote assets:

```
refgenie list
refgenie listr
```

**Populate some assets**

After installing `refgenie`, we have to make sure to install the human b38 `fasta`-data. So, we are going to populate your genome folder with a few assets. You can either pull existing assets or build your own. `Refgenie` will manage them the same way. 

```
refgenie pull hg38/fasta
```

#### Step 3b: 1000G

To infer known variants, we make use of 1000 Genome data [re-called and mapped to b38](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000G_2504_high_coverage/working/20220422_3202_phased_SNV_INDEL_SV/). This directory contains 1000 Genomes Project (1kGP) high-coverage Illumina integrated phased panel which includes filtered SNV, INDEL, and SV (large deletions (DEL), insertions (INS), duplications (DUP), and inversions (INV)) variant calls across all 3,202 1kGP samples, _i.e._ including samples from 'ALL' populations.

You can download these data to some directory, `/path/to/1000G_reference`, as follows:

```
mkdir -v /path/to/1000G_reference
cd /path/to/1000G_reference

for CHR in $(seq 1 22) X; do
   echo "Processing chromosome [${CHR}]"
   if [[ "${CHR}" == "X" ]]; then
      wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000G_2504_high_coverage/working/20220422_3202_phased_SNV_INDEL_SV/1kGP_high_coverage_Illumina.chrX.filtered.SNV_INDEL_SV_phased_panel.v2.vcf.gz
   else
      wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000G_2504_high_coverage/working/20220422_3202_phased_SNV_INDEL_SV/1kGP_high_coverage_Illumina.chr${CHR}.filtered.SNV_INDEL_SV_phased_panel.vcf.gz
   fi
done
```

> Note: Originally, `Monopogen` was developed to infer variants on the autosomal chromosomes. `MonopogenLite` includes inference of X chromosome too.