# Mouse Mutant Resource Structural Variant Detection

This repository holds a [Nextflow](https://www.nextflow.io/) implementation of structural variant callers for mouse data, supporting short-read Illumina based data, PacBio CCS and CLR data, and Oxford Nanopore data. It was developed to provide results that are compatible with the [Mouse Mutant Resource Database](https://mmrdb.jax.org).

JAX users with access to the Sumner cluster will have access to all the necessary programs to run these pipelines on that HPCC environment. The setup for external users may require additional support. These pipelines were written to be portable, but have been designed and tested on a SLURM HPCC environment that uses the [Singularity](https://sylabs.io/singularity) container system.

[Nextflow](https://www.nextflow.io) is a scalable and reproducible scripting language that is used for the development and maintenance of scientific workflows using software containers. Nextflow allows one to write a computational pipeline drawn from a series of intermediate computational steps. The language supports software containers, such as [Docker](https://www.docker.com) and [Singularity](https://sylabs.io/singularity), which encapsulate the programs needed to run each step in the workflow. Taken together, the Nextflow pipelines and software containers allow for self-contained immutable and easily shareable workflows.

## Documentation

1. [Quick Start](Quick-Start/Quick-Start)
2. [Illumina data](Illumina-Documentation/Illumina-Documentation)
3. [PacBio data](PacBio-Documentation/PacBio-Documentation)
4. [Oxford Nanopore data](ONT-Documentation/ONT-Documentation)
5. [Troubleshooting](Troubleshooting/Troubleshooting)