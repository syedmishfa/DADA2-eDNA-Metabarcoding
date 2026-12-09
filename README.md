# DADA2-eDNA-Metabarcoding
eDNA metabarcoding analysis using DADA2 in R
Environmental DNA (eDNA) Metabarcoding Using DADA2

Project Overview

This repository documents a hands-on bioinformatics practical using R and DADA2 to analyse environmental DNA (eDNA) metabarcoding data from Lake Tanganyika, Tanzania.

The dataset is based on Doble et al. (2019) and consists of fish eDNA sequences generated using the MiFish-U 12S marker and Illumina MiSeq sequencing.

Objectives

- Understand the eDNA metabarcoding analysis workflow.
- Perform sequence quality assessment and filtering.
- Infer Amplicon Sequence Variants (ASVs) using DADA2.
- Remove chimeric sequences.
- Assign taxonomy using a reference database.
- Explore biodiversity analysis, including alpha and beta diversity.

Tools and Technologies

- R
- DADA2
- Biostrings
- ShortRead
- Google Colab
- GitHub
- Illumina MiSeq sequencing data

Workflow

1. Import sequencing data.
2. Assess sequence quality.
3. Filter and trim reads.
4. Learn sequencing error rates.
5. Infer ASVs and merge paired-end reads.
6. Remove chimeric sequences.
7. Assign taxonomy using a reference database.
8. Explore diversity metrics and visualisations.

Dataset

The practical uses a subset of Lake Tanganyika fish eDNA data from Doble et al. (2019), including environmental samples and controls. The broader study investigated the use of eDNA metabarcoding to survey diverse tropical fish communities.

Project Status 

Completed — Successfully completed the EMBL-EBI DADA2 eDNA metabarcoding practical, including data preparation, sequence quality assessment, filtering, ASV inference, chimera removal and taxonomic assignment.

The repository contains the practical notebook, dataset-related resources and generated analysis outputs.

About the Author

Syed Mishfa Hussain

MSc Zoology Student | Molecular Ecology and Bioinformatics

This repository documents my practical implementation and exploration of an environmental DNA metabarcoding workflow using R and DADA2.

Research Interests

- Molecular Ecology
- Population Genetics
- Conservation Genomics
- Environmental DNA (eDNA)
- Bioinformatics and Computational Biology

GitHub: "@syedmishfa" (https://github.com/syedmishfa)

Acknowledgements

This practical is based on the EMBL-EBI Environmental DNA training materials, including the DADA2 workflow developed by Katy Maher and Helen Hipperson.

The example dataset originates from the research of Doble et al. (2019) on tropical fish communities in Lake Tanganyika.

All original research and training materials are acknowledged and credited to their respective authors.

References

Doble, C. J. et al. (2019). Testing the performance of environmental DNA metabarcoding for surveying highly diverse tropical fish communities: A case study from Lake Tanganyika. Environmental DNA.

https://doi.org/10.1002/edn3.43

EMBL-EBI: "Exploring Environmental DNA Training" (https://www.ebi.ac.uk/training/online/courses/exploring-environmental-dna/)
