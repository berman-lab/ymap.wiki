Ymap generates two kinds of tracks for every dataset:
* CNV histogram - matches the cartoon CNVs, rounded to the first decimal place. Stored in the GFF3 format.
* Allele ratios - contains all of the heterozygous SNPs that were found in the dataset. Stored in the BED format.

Each track can be downloaded and used with any software that can read the format (such as IGV).

# How to import the tracks into GBrowse

1. Open CGD's [GBrowse](http://www.candidagenome.org/cgi-bin/gbrowse2/gbrowse/candida_21/).
2. Note the **Data Source** drop-down box. Select the data source that matches the reference genome you used to process the dataset in Ymap.
3. Navigate to the **Custom Tracks** tab.
4. Click on **[From a URL]**.
5. Copy the URL specified by Ymap into the text field, and click the **Import** button.

The track should now be visible in the **Browser** tab.

You can disable (or re-enable) the imported tracks through the **Select Tracks** tab.

# How to read the track data

For allele ratios, the color of a call will match the colors used in Ymap for that dataset, and is documented in that dataset's legend. Where applicable, homolog bases will be specified as **[homolog_A/homolog_B]**.

For the CNV tracks, hover with the mouse cursor over the CNV bar. The estimated CNV will appear as a balloon.