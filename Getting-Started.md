### How-To
0.	(First time only)  Check in the text for the letter *Â* which sometimes crops up randomly, if this appears in your script you can remove it.
	Check that you have the following libraries installed in your environment:
	
	`install.packages("tidyverse")`
	`install.packages("readxl")`
	`install.packages("pivottabler")`
	`install.packages("dplyr")`
	`install.packages("openxlsx")`
 
1.	Store the output from the LDIR as an XLSX in folder `/raw` with the file name being sample ID (ex: S_01_02.xlsx). Do not change the worksheet names.
2.	Check the spectral libraries at `/ref` and either add new spectra, or see comment below on refreshing libraries
3.	From around line 12 onwards you will find the variables, following the comments enter your sample ID, weight, and percent analysed.
4.	Line 16 and 17 control the size classification for your output, if you wish to amend this ensure to follow the binning label format of (x,y] and note that they are coterminous groups
5.	Run the code! The pivot table evaluation can take a few moments, don't worry. Your output will be deposited at `/output/<SampleID>.xlsx`
