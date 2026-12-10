# Graph-Based Multi-Omics Integration for Breast Cancer Subtype Classification

A guide for breast cancer molecular subtype classification using multi-omics data and Graph Neural Networks (GNNs).

This repository provides guidelines, resources and practical instructions for developing graph-based machine learning models for multi-omics integration.

## Project overview

The project aims to develop a **Patient Similarity Graph** to integrate multiple omics modalities and predict breast cancer molecular subtypes using TCGA-BRCA data.

Three types of molecular data will be investigated:

- **Gene expression:** transcriptomic profiles.
- **Copy Number Variation (CNV):** genomic alterations.
- **DNA methylation:** epigenomic profiles.

Each patient is represented as a node in a graph, with edges connecting patients with similar molecular profiles. Graph Neural Networks (GNNs) will be used to predict the five PAM50 molecular subtypes.

Experiments will investigate:

- Single-omics versus multi-omics representations.
- Graph-based models versus conventional machine learning approaches.
- Different graph construction and integration strategies.

## Resources

- **TCGA-BRCA:** breast cancer data from The Cancer Genome Atlas.
- **UCSC Xena:** platform for accessing and exploring TCGA molecular datasets.
- **PAM50:** breast cancer molecular subtype classification.
- **HPC documentation:** instructions for accessing and using the university computing cluster.

## Documentation

Please refer to the [Wiki](https://github.com/melottiv/Multi-Omics-Data-Integration-through-GNN-/wiki) for detailed information about:

- Project requirements and experimental design.
- TCGA-BRCA data retrieval and preprocessing.
- Multi-omics data integration.
- Patient Similarity Graph construction.
- Graph Neural Network implementation.
- Model training and evaluation.
- Statistical analysis and error analysis.
- HPC access and SLURM job submission.

## General recommendations

A rigorous experimental approach is preferred over a large number of poorly motivated experiments.

Every experimental choice should be justified, documented and reproducible. Results should be accompanied by appropriate statistical analyses and critical interpretation.
