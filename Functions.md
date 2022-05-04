reclarify consists of three separate functions

### process_spec_lib

### import_spec_lib
This takes multiple outputs from the _process_spec_lib_ routine and merges them into one spectral library.
This allows reference to a 'master' dataset from a remote or local file when running the analysis, allowing mid-process refresh.

**Note: ** The routine takes exported XSLX files, not raw data frames

**Variable List**

`lib1file = the full or relative path to the XSLX file containing the first library`

`lib1sheet = the name of the worksheet that the data is contained within (default = Sheet1)`

`lib2file = the full or relative path to the XSLX file containing the second library`

`lib2sheet = the name of the worksheet that the data is contained within (default = Sheet1)`

### classify_spectral_data