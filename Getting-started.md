### Prerequisites
To analyse data with this package, you will need:
* XLSX export of a particle analysis from Clarity, store this unedited in **/ref**
* CSV export of your particle library/ies from Clarity, store this unedited in **/raw**

## Example code
An example of how to use this script is included in the file example.R in the file root.

## Installing this in RStudio

To install reclarify in RStudio run the command: install_github("UtrechtUniversity/reclarify")

### How-To

1. Using **process_spec_lib(file)** where _file_ is the path to your CSV, and write this to a dataframe. Example:

`df.library1 <- process_spec_lib("C:/file1.csv")`

2. You can either manipulate your data frame in R, in which case there is no need to export it to an XLSX file. However, if you wish to run multiple analyses from separate machines or after power cycling your machine, export the library to an XLSX file in your working directory.

3. If you have multiple libraries, bind then together using **import_spec_lib(lib1file, lib1sheet, lib2file, lib2sheet)**. Example:

`df.SpecLib <- import_spec_lib("C:/ref/lib1.xlsx","Sheet1","C:/ref/lib2.xlsx","Sheet1")`

4. You can now classify your spectral data using **classify_spectral_data(LDIRData, SpecLib, HitRate, SizeClass)**

`df.ClassifiedParticles <- classify_spectral_data(df.LDIRData,df.SpecLib,0.9,c(0,4,8,16,31,62,125,250,500,1000)`

5. From around line 12 onwards you will find the variables, following the comments enter your sample ID, weight, and percent analysed.

6. Line 16 and 17 control the size classification for your output, if you wish to amend this ensure to follow the binning label format of (x,y] and note that they are coterminous groups

7. You may wish to export your data as a pivot table, the code will do this for you and export it to **/output** with the sample ID. This can take some time with little response, please be patient!