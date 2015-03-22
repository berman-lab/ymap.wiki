Ymap generates many files during its operation. This page documents the format of each.

# Reference genome

## figure_description.txt

Contains information about the chromosomes of the genome. In particular, contains a mapping between the chromosome names and their indices in Ymap scripts.

# Dataset genome

## Common_CNV.mat

CNVplot2 - a one-dimensional cell of matrices. The cell indices are chromosome numbers. The cell values are one-dimensional matrices. Each matrix is a list of estimated CNVs per bin.