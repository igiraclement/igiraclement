# Clement Igiraneza

**Bioinformatics Pipeline Developer | Nextflow & nf-core | Pathogen Genomics | Genomic Epidemiology**

I develop and improve reproducible bioinformatics workflows for pathogen genomic analysis. My interests include workflow development, pipeline testing and validation, genomic data analysis, and the application of computational approaches to infectious disease surveillance.

I contribute to open-source bioinformatics through the [nf-core](https://nf-co.re/) community, particularly the [pathogenepidemiology](https://github.com/nf-core/pathogenepidemiology) workflow.

## Technical Interests and Skills

- **Workflow development:** Nextflow, nf-core conventions and pipeline configuration.
- **Testing and validation:** nf-test, process testing, stub testing, integration testing and snapshots.
- **Genomic analysis:** Variant analysis, consensus sequences, multiple-sequence alignment and phylogenetic workflows.
- **Pathogen genomics:** Malaria genomics, antimicrobial resistance and genomic epidemiology.
- **Computing tools:** Linux, Bash, Git and Docker.
- **Sequencing technologies:** Illumina and Oxford Nanopore sequencing.

## Open-source Contributions

### nf-core/pathogenepidemiology

I proposed the concept for nf-core/pathogenepidemiology: a profile-based Nextflow pipeline for genomic epidemiology of predefined pathogens. I have also contributed to its development through workflow engineering, testing and validation, resource configuration, and phylogenetic analysis, with an initial focus on malaria genomic surveillance.

**Workflow engineering and resource configuration**
- [PR #53](https://github.com/nf-core/pathogenepidemiology/pull/53) — Added configurable process resource limits for CPUs, memory and execution time.
- [PR #34](https://github.com/nf-core/pathogenepidemiology/pull/34) — Improved HMMIBDRS resource configuration using process labels.

**Phylogenetic and genomic analysis**
- [PR #69](https://github.com/nf-core/pathogenepidemiology/pull/69) — Implemented multi-contig consensus alignment for phylogenetic analysis, including per-contig alignment and concatenation.
- [PR #81](https://github.com/nf-core/pathogenepidemiology/pull/81) — Made phylogenetic analysis optional for minimal test runs while preserving the default behaviour.

**Testing and validation**
- [PR #23](https://github.com/nf-core/pathogenepidemiology/pull/23) — Added a process test for reference FASTA decompression.
- [PR #30](https://github.com/nf-core/pathogenepidemiology/pull/30) — Improved BBDUK_CUSTOM process tests and stub outputs.
- [PR #33](https://github.com/nf-core/pathogenepidemiology/pull/33) — Added a stub test for the GATK_MOI subworkflow.
- [PR #35](https://github.com/nf-core/pathogenepidemiology/pull/35) — Added a process test for reference FASTA downloading.

**Documentation**
- [PR #19](https://github.com/nf-core/pathogenepidemiology/pull/19) — Updated workflow citations.

All nine contributions above were merged into the nf-core/pathogenepidemiology repository.

**Additional contribution (under review)**

- [PR #95](https://github.com/nf-core/pathogenepidemiology/pull/95) — Improved consensus FASTA generation by representing explicitly missing VCF genotypes as `N`, with nf-test regression coverage.
### Malaria WGS integration testing

I developed the original malaria whole-genome sequencing integration test for the pathogenepidemiology workflow in [PR #74](https://github.com/nf-core/pathogenepidemiology/pull/74). The work was subsequently carried forward and completed through [PR #85](https://github.com/nf-core/pathogenepidemiology/pull/85), led by Bilal Asser.

## Research and Other Projects

- [pathogenepidemiology](https://github.com/igiraclement/pathogenepidemiology) — Contributions to a profile-based pathogen genomic epidemiology workflow.
- [pathogen-workflow-validation-review](https://github.com/igiraclement/pathogen-workflow-validation-review) — Scoping review of testing, validation and reproducibility in pathogen genomic workflows.

## Recognition and Community

- **nf-core Ambassador, 2026**
- **Chinese Government Scholarship (CSC)** — Outstanding International Student Award, 2019.

## Selected Publication

Igiraneza C. et al. (2026). *Workflow Management Systems and Reproducible Pipelines for Plasmodium falciparum Genomic Surveillance: Tools, Design Principles and Infrastructure Challenges.*

[Malaria Journal (2026)](https://doi.org/10.1186/s12936-026-06123-4)

## Education

- **MSc, Molecular Biology and Biochemistry** — Lanzhou University of Technology, China, 2019.
- **BSc, Biotechnology** — National University of Rwanda, 2012.

## Collaboration Interests

Interested in collaborating on:

- Reproducible bioinformatics workflow development.
- Nextflow and nf-core pipeline engineering.
- Malaria and other pathogen genomic surveillance.
- Workflow testing, validation and computational reproducibility.
