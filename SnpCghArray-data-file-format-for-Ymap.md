### SNP-cgh format for [Ymap](http://lovelace-umh.cs.umn.edu/hapmap/bermanlab/)

1. SnpCgh microarray

Tab-delimited text with the following format :
46 header rows, followed by data rows with the following columns.
* 1st column: probe ID/name.
* 4th column: probe channel 1 data.
* 5th column: probe channel 2 data.
* 6th column: probe channel ratio data.
* 7th column: probe channel log2ratio data.

Line 46 will contain column headers, similar to: NAME/ID	[ignored]	[ignored]	AMPCH1	AMPCH2	RATIO_CH1/CH2	LOG2RATIO_CH1/CH2

Unused columns 2 and 3 in each data lines should contain some text.

Extra columns are ignored.