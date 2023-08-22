# mmrSVD Quick Start Guide

Below we present guides for getting started for two groups of users:

1. [Quick Start for JAX Users](Quick-Start/Quick-Start#quick-start-for-jax-users)
1. [Quick Start for non-JAX Users](Quick-Start/Quick-Start#quick-start-for-non-jax-users)

## Quick Start for JAX Users

1.  Secure shell login to Sumner:    
`ssh login.sumner.jax.org`

1. Connect to a compute node:  
`srun -p compute -q batch -N 1 -n 1 --mem 2G -t 01:00:00 --pty bash` 
Note: This instance is only to obtain the pipelines and launch Slurm pipeline jobs. It is not for running pipelines, therefore the request time reservation is only 1 hour.

1.  Clone Repo (or Pull Updated Repo):   
`git clone https://github.com/TheJacksonLaboratory/mmrSVD.git`

1. Change to the directory that contains the downloaded mmrSVD files
`cd mmrSVD` 

1. Create a run script and start test run:  

For **Illumina** data aligned to **GRCm38** (full parameter options here [Illumina data](Illumina-Documentation/Illumina-Documentation))

```
#!/bin/bash

#SBATCH --job-name=nf_mmrSVD
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 24:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow

# RUN TEST PIPELINE
nextflow main.nf \
  -profile sumner \
  --workflow illumina \
  --pubdir '/flashscratch/${USER}/outputDir' \
  -w '/flashscratch/${USER}/outputDir/work' \
  --fastq1 <PATH_TO_ILLUMINA_FASTQ1> \
  --fastq2 <PATH_TO_ILLUMINA_FASTQ2> \
  --fasta /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa \
  --fasta_index /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa.fai \
  --bwa_index /projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.primary_assembly.fa \
  --sampleID <SAMPLE_ID>
```

For **PacBio CCS** data aligned to **GRCm38** (full parameter options here [PacBio data](PacBio-Documentation/PacBio-Documentation))

```
#!/bin/bash

#SBATCH --job-name=nf_mmrSVD
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 24:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow

# RUN TEST PIPELINE
nextflow main.nf \
  -profile sumner \
  --workflow pacbio \
  --pbmode CCS \
  --pubdir '/flashscratch/${USER}/outputDir' \
  -w '/flashscratch/${USER}/outputDir/work' \
  --fastq1 <PATH_TO_PACBIO_CCS_FASTQ> \
  --fasta /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa \
  --fasta_index /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa.fai \
  --minimap2_index /projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/minimap2/Mus_musculus.GRCm38.dna.primary_assembly.mmi \
  --sampleID <SAMPLE_ID>
```

For **PacBio CLR** data aligned to **GRCm38** (full parameter options here [PacBio data](PacBio-Documentation/PacBio-Documentation))

```
#!/bin/bash

#SBATCH --job-name=nf_mmrSVD
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 24:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow

# RUN TEST PIPELINE
nextflow main.nf \
  -profile sumner \
  --workflow pacbio \
  --pbmode CLR \
  --pubdir '/flashscratch/${USER}/outputDir' \
  -w '/flashscratch/${USER}/outputDir/work' \
  --fastq1 <PATH_TO_PACBIO_CLR_FASTQ> \
  --fasta /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa \
  --fasta_index /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa.fai \
  --minimap2_index /projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/minimap2/Mus_musculus.GRCm38.dna.primary_assembly.mmi \
  --sampleID <SAMPLE_ID>
```

For **Oxford Nanopore** data aligned to **GRCm38** (full parameter options here [Oxford Nanopore data](ONT-Documentation/ONT-Documentation))

```
#!/bin/bash

#SBATCH --job-name=nf_mmrSVD
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 24:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow

# RUN TEST PIPELINE
nextflow main.nf \
  -profile sumner \
  --workflow ont \
  --pubdir '/flashscratch/${USER}/outputDir' \
  -w '/flashscratch/${USER}/outputDir/work' \
  --fastq1 <PATH_TO_ONT_FASTQ> \
  --fasta /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa \
  --fasta_index /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.primary_assembly.fa.fai \
  --minimap2_index /projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/minimap2/Mus_musculus.GRCm38.dna.primary_assembly.mmi \
  --sampleID <SAMPLE_ID>
```

Submit the script using the submission system `sbatch run.sh` 

**Notes:** 

1. You must specify a path to the reference genome FASTA file. These workflows were developed to work with the naming conventions found in the [Ensembl project](https://useast.ensembl.org/Mus_musculus/Info/Index). You can also specify paths to the `fasta_index` and relevant aligner indices, but these are not required and will be generated by the workflows as needed.

1. Other than the reference FASTA, all other references (genes, exons, regulatory regions, previously-identified SVs) are bundled inside the relevant containers and so do not need to be manually downloaded. Each of these can be overridden with parameters if you would prefer to use your own annotations, see pipeline documentation for details.

1. The default references used by the pipeline are for **GRCm38**. If you are using a **GRCm39** FASTA, you can specify **GRCm39** reference files with the parameter `--genome_build GRCm39`

1. For all pipelines, running the flag `--help` (e.g, `~/nextflow <PATH>/<TO>/main.nf --workflow pacbio --help`) will print help documentation for that pipeline and quit.

## Quick Start for non-JAX users

### [Install Nextflow](https://www.nextflow.io/index.html#GetStarted)

Nextflow runs as a standalone application, which can be downloaded with the following command: 

```
curl -s https://get.nextflow.io | bash
```

Once you have downloaded Nextflow, ensure it that the tool is located in directory in your PATH, or when calling `Nextflow` ensure you use the full path to the executable. For example `/home/$USER/nextflow` 

### Install mmrSVD

```
git clone https://github.com/TheJacksonLaboratory/mmrSVD.git
```

### Run mmrSVD

The workflow itself is designed for use in `SLURM` based HPC environments with `Singularity`, or in local environments with `Singularity` availability. See [https://singularity.lbl.gov/](https://singularity.lbl.gov/) for Singularity install information. 

The workflows can use a profile to submit tasks to the HPC environment, see the file [`sumner.config`](https://github.com/TheJacksonLaboratory/mmrSVD/tree/main/config/profiles/sumner.config) for an example of a profile for a `SLURM` environment that uses `Singularity`. Additional guidance for writing profile files can be found in the [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html#config-profiles).

The workflow can be launched using a wrapper script e.g., `run_mmrSVD_slurm.sh` 

**note**: this example is for PacBio CCS data, compare with the examples in the [Quick Start for JAX Users](Quick-Start/Quick-Start#quick-start-for-jax-users) section above for options for other data types.

```
#!/bin/bash
#SBATCH --job-name=nf_mmrSVD
#SBATCH -p <PARTITION_NAME>
#SBATCH -q <QUEUE_NAME>
#SBATCH -t 10:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

export NXF_SINGULARITY_CACHEDIR=<PATH>
	
module load singularity
	
nextflow main.nf \
  -profile <CUSTOM_PROFILE_NAME> \
  --workflow pacbio \
  --pbmode CCS \
  --pubdir 'outputDir' \
  -w 'outputDir/work' \
  --fastq1 <PATH> \
  --fasta <PATH> \
  --sampleID <STRING>
```

**Notes:**  
1. We are specifying a cache location for singularity images. This is optional, and if not specified containers will be downloaded into the work directory (`-w`).
`export NXF_SINGULARITY_CACHEDIR=/path/to/sing_cache`

1. You must specify a path to the reference genome FASTA file. These workflows were developed to work with the naming conventions found in the [Ensembl project](https://useast.ensembl.org/Mus_musculus/Info/Index). You can also specify paths to the `fasta_index` and relevant aligner indices, but these are not required and will be generated by the workflows as needed.

1. Other than the reference FASTA, all other references (genes, exons, regulatory regions, previously-identified SVs) are bundled inside the relevant containers and so do not need to be manually downloaded. Each of these can be overridden with parameters if you would prefer to use your own annotations, see pipeline documentation for details.

1. The default references used by the pipeline are for **GRCm38**. If you are using a **GRCm39** FASTA, you can specify **GRCm39** reference files with the parameter `--genome_build GRCm39`

1. To run the above example, `nextflow` must be in your path. Otherwise, specify the absolute path of the executable

1. For all pipelines, running the flag `--help` (e.g, `~/nextflow <PATH>/<TO>/main.nf --workflow pacbio --help`) will print help documentation for that pipeline and quit.