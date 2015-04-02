Ymap generates two kinds of tracks for every dataset:
* CNV histogram - matches the cartoon CNVs, rounded to the first decimal place. Stored in the GFF3 format.
* Allele ratios - contains all of the heterozygous SNPs that were found in the dataset. Stored in the BED format.

Each track can be downloaded and used with any software that can read the format (such as IGV).

In order to import the tracks into CGD's GBrowse, do the following:

1. Open CGD's [GBrowse](http://www.candidagenome.org/cgi-bin/gbrowse2/gbrowse/candida_22/).
2. Note the **Data Source** selection box. Select the data source that matches the reference genome you used to process the dataset in Ymap.
3. Navigate to the **Custom Tracks** tab.
4. Click on **[From a URL]**.
5. Copy the URL specified by Ymap into the text field, and click the **Import** button.

The track should now be visible in the **Browser** tab.

You can disable (or re-enable) the imported tracks through the **Select Tracks** tab.