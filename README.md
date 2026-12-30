
# GRNFormer: Reproduction and Extension

## About the Project

The aim of this project is to implement GRNFormer for gene
regulatory network (GRN) inference, reproduce the results
of the original paper, and investigate a possible improvement
to the method.

## Reference Paper

GRNFormer: Accurate Gene Regulatory Network Inference
Using Graph Transformer

Akshata Hegde and Jianlin Cheng, Bioinformatics, 2026.

- Paper: https://doi.org/10.1093/bioinformatics/btag144
- Original code: https://github.com/BioinfoMachineLearning/GRNformer

## Proposed Idea

In the original paper, Pearson correlation is used to construct
the gene co-expression network.

The proposed idea is to combine Pearson and Spearman
correlations and investigate whether this modification
can improve gene regulatory network inference.

## Datasets

- BEELINE
- DREAM5
- PBMC 3k

## Evaluation Metrics

- AUROC
- AUPRC
- F1-score
- Precision and Recall

## Status

Work in progress.
