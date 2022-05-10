## Project Goals

The goal of this project is to:

1. Automate grouping and classification of spectral analyses as well as the pre-processing work required to process the outputs from the software.
2. Implement best-practice in ‘tidy’ data handling of reference and sample data following [Wickham (2014)](https://doi.org/10.18637/JSS.V059.I10)
3. Increase replicability and applicability of the LDIR data analysis workflow through automation and documentation 
4. Critically document the inbound and outbound data flows and identify areas for future improvement 
5. Extend usability and applicability of the software by embracing the [core values of open science and open data](https://opendatahandbook.org/guide/en/what-is-open-data/).

## Decisions

The statistical programming language R (The R Foundation) was chosen as it is available free of charge, runs on multiple operating systems, is released with an open-source software licence, and is well developed and maintained. 

MATLAB (The MathWorks, Inc.) was - despite its strong market share - discounted due to the cost of the licence being a barrier to onward use of the software package, especially outside of academia.

Python (Python Software Foundation) was considered as a possible contender however after direct consultation with users in the research facility in Germany, a strong preference was elicited for the use of the R language as this provided not only further statistical and programming capabilities, but was also the default statistical programming language for the centre.

The software is released under the terms of the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html) as this permits as much possible reworking and reuse globally, whilst ensuring that any resultant versions are not made ‘closed source’, i.e. that any improvements are shared back with the community. 

## Spectral libraries 

The spectral libraries are held within the [Agilent Clarity®](https://www.agilent.com/en/product/molecular-spectroscopy/ldir-chemical-imaging-spectroscopy/ldir-software/agilent-clarity-software) software and can be exported either as SPC files (binary format) with spectral data, or a comma separated value data file (CSV) of the spectral data. SPC files were not possible to open in text editors due to the data encryption. 

The export of the library provides a separate column for each row, with the spectral name as the column heading. An example of the data export for the spectral library is provided below.  Each library must be exported as its own CSV file, and it is common that one analysis will refer to multiple libraries, especially as the LDIR 8700 Chemical Imaging System (Agilent Technologies, Inc.) can perform both LDIR and ATR spectroscopic analysis. 

The wavenumber field on the left for LDIR libraries runs from 976 to 1800 cm-1 (413 rows) which is indicative of the spectral range of the apparatus. The values given below each spectra are always < 1.0 and given to 16 decimal places. For this project, two libraries were in use:

* Hereon Microplastic Library (521 spectra)
* Microplastics Starter 1.0 (141 spectra)

## Particle Analysis

Particle analysis in the software produces both a SAM file, which was encrypted by Agilent Technologies and inaccessible, and a Microsoft Excel (XLSX) output. 
An example output is shown below and the fields have been mapped on the following page. The workbook contained two sheets, one called Info and the other called Particles.

* The Info sheet contained basic information on the analysis run, the machine it was run on, and total number of particles analysed. The information was presented in human-friendly format, without row headers.

* The Particles sheet contained one row per analysed particle, with row headers in a more machine-readable format.

## Evaluation

Due to the closed-nature of spectral libraries, it was only possible to test with the data available at the Helmholtz-Zentrum Hereon. Data was tested on a fresh install of RStudio and R v4.1.3 on a separate computer, using raw data files from the LDIR 8700.

Issue and bug tracking has been used within [GitHub](https://github.com/UtrechtUniversity/reclarify/issues) to control development and will continue to be used for issue tracking after release to the wider community. For the sake of brevity the reader is requested to review the issue history and statistics in GitHub to see development history.

## Manufacturer's Recommendations

Recommendations 
I would recommend the following amendments be made to the Agilent Clarity® software to support the further use of data produced by the system:

* Implementation of a family or grouping system (e.g. single field with a family code) in the system to alleviate the manual workload of maintaining separate spectral mappings.
* Allow spectra to be archived or deactivated without being deleted to support historical analyses. 
* Permit read-only access to spectral data library on the PC
* Allow direct integration with web based spectral libraries, such as Open Specy

These comments were submitted to Agilent Technologies, Inc. via their point of contact at the Helmholtz-Zentrum Hereon. It is hoped that these comments will be included in the development cycle for the software. 
