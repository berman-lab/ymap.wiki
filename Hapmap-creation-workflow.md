1. hapmap.install_3.php - creates the hapmap folders and associated configuration and log files. Important parameter - referencePloidy. "One diploid" is 2, "two haploid" is 1.
2. hapmap.install_4.sh - for two haploids:
  1. Copy SNP_CNV_v1.zip of both haploids into the hapmap folder, and unzip them (they are indexed as 1 and 2).
  2. Run hapmap.preprocess_haploid_parents.py in hapmap mode. This script goes over both of the above datasets, and adds to the hapmap only those coordinates which are both homozygous (defined as allelic ratio >= 0.5) and different in the both datasets. Output is saved as SNPdata_parent.txt. Note: 0 in the phasing info column means that no correction is needed (per script).
  3. The original files from (i) are deleted.