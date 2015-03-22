Ymap generates many files during its operation. This page documents the format of each.

# Reference genome

## figure_description.txt

Contains information about the chromosomes of the genome. In particular, contains a mapping between the chromosome names and their indices in Ymap scripts.

# Dataset genome

## Common_CNV.mat

CNVplot2 - a one-dimensional cell of matrices. The cell indices are chromosome numbers. The cell values are one-dimensional matrices. Each matrix is a list of estimated CNVs per bin.

## SNP_v4.mat

Created by LOH_hapmap_v4.m.

chr_SNPdata - a two dimensional cell. The row indices are chromosomes. There are four columns:

1. Phased data - allelic ratios correlated with a hapmap (if given).
2. Unphased data - allelic ratios not correlated with a hapmap.
3. Phased coordinates - the SNP coordinates correlated with a hapmap (if given).
4. Unphased coordinates - the SNP coordinates not correlated with a hapmap.