## Prerequisites
To analyse data with this package, you will need:
* XLSX export of a particle analysis from Clarity, store this unedited in **/ref**
* CSV export of your particle library/ies from Clarity, store this unedited in **/raw**



### Installing this in RStudio

To install reclarify in RStudio run the command: devtools::install_github("UtrechtUniversity/reclarify")

### How-To

1. Using **process_spec_lib(file)** where _file_ is the path to your CSV, and write this to a dataframe. Example:

`df.library1 <- process_spec_lib("C:/file1.csv")`

2. You can either manipulate your data frame in R, in which case there is no need to export it to an XLSX file. However, if you wish to run multiple analyses from separate machines or after power cycling your machine, export the library to an XLSX file in your working directory.

3. If you have multiple libraries, bind then together using **import_spec_lib(lib1file, lib1sheet, lib2file, lib2sheet)**. Example:

`df.SpecLib <- import_spec_lib("C:/ref/lib1.xlsx","Sheet1","C:/ref/lib2.xlsx","Sheet1")`

4. You can now classify your spectral data using **classify_spectral_data(LDIRData, SpecLib, HitRate, SizeClass)** which will return a grouped and classified dataset. You can then export this as a CSV, Excel workbook, or process it further.

`df.ClassifiedParticles <- classify_spectral_data(df.LDIRData,df.SpecLib,0.9,c(0,4,8,16,31,62,125,250,500,1000)`

### Example code
An example of how to use this script is included in the file [example.R](https://github.com/UtrechtUniversity/reclarify/blob/main/example.R) in the file root. 

1. The example code is driven by a user prompt and will automatically pick an input and output file based upon this data. If you wish to change this, or define it in your code, change the code block from line 28 accordingly.

2. This code uses the default size classifications as given in the [function documentation](https://github.com/UtrechtUniversity/reclarify/wiki/Functions#classify_spectral_data). If you want to change the size classifications, you should insert this after the HitRate value at line 41.

3. The example code dumps the output into *output/[Sample_ID]/* with a filename of the sample ID, as both CSV of the raw dataframe and an XLSX with the computed statistics. You may find it helpful to use the [pivottabler](http://www.pivottabler.org.uk/) package in R to help group and process your data accordingly, however this is a very slow process.