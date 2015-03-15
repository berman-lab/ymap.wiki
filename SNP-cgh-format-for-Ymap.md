### SNP-cgh format for [Ymap](http://lovelace-umh.cs.umn.edu/hapmap/bermanlab/)

1. The number of header lines should be 46 lines.
2. The file should be saved as a tab-delimited-text file.
3. There are 34 columns.
4. The column headers should be:

NAME/ID	
CONFIDENCE
FLAG	
AMPCH1	
AMPCH2	
RATIO CH1/CH2	
LOG2RATIO CH1/CH2	
LOG10RATIO CH1/CH2	
RATIO CH2/CH1	
LOG2RATIO CH2/CH1	
LOG10RATIO CH2/CH1	
SUM	
LOG2SUM	
LOG10SUM	
PRODUCT	
LOG2PRODUCT	
LOG10PRODUCT	
P ON CH1	
P ON CH2	
RADIUS	
UNIFORMITY	
CIRCULARITY	
GRID OFFSET	
CHROMOSOME	
POSITION	
COPY #	
TYPE	
QUALITY	
CYTO LOCN	
SD 
LOG2REPLICATES	
DISPLAY	
OMIM	
DISEASE	
GC CONTENT


* See correct file for example:


Created by BlueFuse for Microarrays v3.6(7145)											
####################################################################################################											
BUILD: 7145											
DATE: 7/7/2011											
EXPERIMENT: 070511 E											
CH1: U:\Desktop\070511 Darren microarrays\0006\0006 E rotated.tif											
CH2: U:\Desktop\070511 Darren microarrays\0006\0006 E rotated.tif											
FRAME CH1: 2											
FRAME CH2: 1											
GAL: U:\Desktop\arrayii ntd2+, agilent\agilentcgh 8x60k chr order.gal											
CLONEFILE: 											
CLONETEXT: 											
CONFIDENCE FLAGS: 0.00 < E < 0.10, 0.10 < D < 0.30, 0.30 < C < 0.70, 0.70 < B < 0.90, 0.90 < A < 1.00											
											
PROTOCOL USED: No											
PROCESS ORDER: Normalization then Exclusion											
NORMALIZATION: Block Lowess (f = 1/4, iter = 3) excluding all with text <CONTROLS> ((-)*, DarkCorner, NA*, NC*, SM*)											
EXCLUSION: PON Ch1 OR Ch2 less than 0.6 OR Amp Ch1 OR Ch2 less than 200 OR Quality less than 1 OR Confidence less than 0.4											
COMBINE BY: Mean											
IDENTIFY REPLICATES BY: ID											
CGH CALLING: 											
											
REFERENCE: Wu, Kerr and Churchill(2002), MAANOVA: A Software Package for the Analysis of Spotted cDNA Microarray Experiments, Chapter of The analysis of gene expression data: methods and software, Springer.											
####################################################################################################											
											
ARRAY QC START:											
Confidence Flags (%)		A	B	C	D	E					
		3.58	42.78	26.32	11	16.31					
SD of Log2Ratio			1.3								
Median SD Between Replicates			0.44								
Mean Ch1 Spot Amplitude			1916.13								
Mean Ch2 Spot Amplitude			2284								
SBR Ch1			34.01								
SBR Ch2			21.31								
ARRAY QC END:											
####################################################################################################											
											
ARRAY START:											
Total Spots	Included	Excluded	%Included								
62976	42181	20795	66.98								
CHROMOSOME SUMMARY START:											
CHROMOSOME SUMMARY END:											
ARRAY END:											
####################################################################################################											
											
NAME/ID	CONFIDENCE	FLAG	AMPCH1	AMPCH2	RATIO CH1/CH2	LOG2RATIO CH1/CH2	LOG10RATIO CH1/CH2	RATIO CH2/CH1	LOG2RATIO CH2/CH1	LOG10RATIO CH2/CH1	SUM
