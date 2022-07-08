## Introduction
Microplastic research is a rapidly developing element at the intersection of geoscience and analytical chemistry. Analysis of microplastic, polymer, and material data is most recently being undertaken using the Agilent 8700 LDIR Chemical Imaging System ([Hildebrandt, et. al. (2021)](https://www.agilent.com/cs/library/applications/application-marine-microplastics-8700-ldir-5994-2421en-agilent.pdf); [Hildebrandt, et. al. (2020)](https://doi.org/10.2139/ssrn.3961974)). The spectral analysis of slides created many rows of data which was manually evaluated to sort into material class groups, size classes, and proportions of data. 

This work has been historically done at the Helmholtz-Zentrum Hereon (Geesthacht, DE) through one-off/local excel spreadsheets and supplemented with manual data handling tasks. This introduced operator bias impacting the ability to compare datasets both within the technique (LDIR) but also across techniques (ex. Raman, FTIR). However despite the work of the centre being published in mutltiple scientific journal articles, the decision making logic and processes for analysing the data have not been published. Therefore there is a direct need for an automated decision making process to be made public, despite the small-scale application ([Barnes, 2010](https://doi.org/10.1038/467753a))


## Project Goals

The goal of this project is to:

1. Automate grouping and classification of spectral analyses as well as the pre-processing work required to process the outputs from the software.
2. Implement best-practice in ‘tidy’ data handling of reference and sample data following [Wickham (2014)](https://doi.org/10.18637/JSS.V059.I10)
3. Increase replicability and applicability of the LDIR data analysis workflow through automation and documentation 
4. Critically document the inbound and outbound data flows and identify areas for future improvement 
5. Extend usability and applicability of the software by embracing the [core values of open science and open data](https://opendatahandbook.org/guide/en/what-is-open-data/).

At the request of the Helmholtz-Zentrum Hereon, a further workpackage was added to allow the automated running and processing of data on a regular basis through the use of batch scripts on a server. (see [automate.R](https://github.com/UtrechtUniversity/reclarify/blob/main/automate.R))

## Existing workflow

A local spreadsheet was produced by the Helmholtz-Zentrum Hereon (Geesthacht, DE) which took output from the spectroscopy software and formatted this into grouping tables. It comprised of five tabs:

| Sheet | Function 
|-------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Info  | Paste of the Info page from the spectral analysis                                                                                           |
| Polymerclasses | Manual grouping of polymer library names into groupings                                                                            |
| LDIR_Raw_data | Paste of the Particles page from the spectral analysis, however the Match and Notes fields were not present and had to be manually removed each time |
| Particles | Structured IF statements that took data from the LDIR page and grouped them based upon their identification, and discarded any particles with a hit rate below 0.8 |
| Evaluation | PivotTable which clustered data from the previous pages to show size groupings and summed particles, plus basic summary statistics     |

**Example screenshots of existing workflow:**

![Image of polymer classes spreadsheet](https://github.com/joey4247/oddtasks/blob/main/polymerclasses.png) ![Image of pivottable output](https://github.com/joey4247/oddtasks/blob/main/excelpivot.png)

The Polymerclasses sheet is where the library is maintained and updated, however as there was no way to import data from the LDIR this had to be updated manually each time new spectra were used.
Additionally, there was no checking process to identify if any particles were not matched, this was then manually added into the Evaluation sheet.

The Evaluation sheet produced grouped and classified output for the polymer data that had been input. This required manual checking that the number of particles given to the sheet were output, this resulted in a manual field being added but was not automated.

It was not possible to add further Polymer classes to the output without substantially reworking the spreadsheet which caused multiple issues, partly related to the fact that it had been written using German excel commands in an older version of the software.

A number of instances of observed use resulted in failure of the PivotTable due to the incorrect copying over of data erasing formulae.
The spreadsheet also required a ‘master’ copy to be saved for future issues, but this resulted in the library becoming outdated between copies of the spreadsheet as there was no original source copy.

Analysis of the existing workflow identified the following shortcomings:

| Issue | Proposed resolution |
|-------|---------|
| The encoding of the export for the spectral libraries and analyses was incorrect which resulted in the mistranslation of special symbols (i.e. μ) to an erroneous character, Â. | Code - Include steps to detect and remove the erroneous characters in the matching routine |
| The export of the spectral library contains the type of spectra, i.e. “(Absorbance)” which was not reflected in the exports of the particle analyses. | Code - Include code steps to remove the spectra type before matching |
| There was no grouping or ‘family’ function in the software, and so multiple spectra for similar particles had to be named manually. This meant that there was no built-in logic in the system to identify which spectra are part of what polymer class. As there was no standard naming process in place at the centre, this meant that spectra must be manually classified for analysis. | Code - Build library pre-processing routine so that users can manually classify data to their wishes. |
| The analysis software did not allow for direct consultation of external spectral libraries, such as Open Specy (Cowger et al., 2021). Agilent Technologies had chosen to only support one-way (outbound) integration with the Bio-Rad software, and instead relied on the use of the CSV export function for further analysis. | None - Not possible to integrate directly with spectral library, recommendation written to manufacturer |
| The spectral library did not permit archiving or deactivation of spectra, and instead these were deleted from the library by the staff. This caused issues whereby spectral analyses carried out some time ago, or some-time in the future, may fail to match the currently loaded spectral library. | Code – Ensure that non-matched particles are identified in reports. Recommendation written to manufacturer. |
| Some spectra were entered in both libraries. | Code – Ensure spectra are only in the list once |
| The spreadsheet produced by the centre was difficult to adjust and spectral groupings had to be manually populated for each coding run | Code – Separate matching and library routines so that the library is generated once and used for a number of analyses |
| As the analysis software was continuously modified, a number of changes had been made to the software by the manufacturer which required staff to manually reprocess each exported file to fit the local spreadsheet, adding extra time. | Code – Refer to columns by name and not by column position to ensure that changes in the export layout do not effect analysis. |

## Decisions

The statistical programming language R (The R Foundation) was chosen as it is available free of charge, runs on multiple operating systems, is released with an open-source software licence, and is well developed and maintained. 

MATLAB (The MathWorks, Inc.) was - despite its strong market share - discounted due to the cost of the licence being a barrier to onward use of the software package, especially outside of academia.

Python (Python Software Foundation) was considered as a possible contender however after direct consultation with users in the research facility in Germany, a strong preference was elicited for the use of the R language as this provided not only further statistical and programming capabilities, but was also the default statistical programming language for the centre.

The software is released under the terms of the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html) as this permits as much possible reworking and reuse globally, whilst ensuring that any resultant versions are not made ‘closed source’, i.e. that any improvements are shared back with the community. 

## Spectral libraries 

The spectral libraries are held within the [Agilent Clarity®](https://www.agilent.com/en/product/molecular-spectroscopy/ldir-chemical-imaging-spectroscopy/ldir-software/agilent-clarity-software) software and can be exported either as SPC files (binary format) with spectral data, or a comma separated value data file (CSV) of the spectral data. SPC files were not possible to open in text editors due to the data encryption. 

The export of the library provides a separate column for each row, with the spectral name as the column heading. An example of the data export for the spectral library is provided below.  Each library must be exported as its own CSV file, and it is common that one analysis will refer to multiple libraries, especially as the LDIR 8700 Chemical Imaging System (Agilent Technologies, Inc.) can perform both LDIR and ATR spectroscopic analysis. 

**Example of spectral library export**

![Example of spectral library export as spreadsheet csv](https://github.com/joey4247/oddtasks/blob/main/speclib.png)

The wavenumber field on the left for LDIR libraries runs from 976 to 1800 cm-1 (413 rows) which is indicative of the spectral range of the apparatus. The values given below each spectra are always < 1.0 and given to 16 decimal places. For this project, two libraries were in use:

* Hereon Microplastic Library (521 spectra)
* Microplastics Starter 1.0 (141 spectra)

## Particle Analysis

Particle analysis in the software produces both a SAM file, which was encrypted by Agilent Technologies and inaccessible, and a Microsoft Excel (XLSX) output. 
An example output is shown below and the fields have been mapped on the following page. The workbook contained two sheets, one called Info and the other called Particles.

* The Info sheet contained basic information on the analysis run, the machine it was run on, and total number of particles analysed. The information was presented in human-friendly format, without row headers.

* The Particles sheet contained one row per analysed particle, with row headers in a more machine-readable format.

**Screenshots of the data:**

![info sheet](https://github.com/joey4247/oddtasks/blob/main/particleanalysis.png) ![particle sheet](https://github.com/joey4247/oddtasks/blob/main/particlesheet.png)

## Code routines
The process is therefore split into the following routines:
* **process_spec_lib** - converts raw spectral library data into a keyable list
* **import_spec_lib** - allows the user to maintain libraries on a (shared) drive and consolidate them on the fly
* **classify_spectral_data** - analyses particles and groups them by polymer class and size

It was deemed outside the scope of the project to develop any graphing or exporting functionalites, as these are well covered by other public packages, however an example script is provided ([see example.R](https://github.com/UtrechtUniversity/reclarify/blob/main/example.R)) to show how the code can be applied with real-world data.

## Expectations

The user was assumed to have access to the following files:
* XLSX of particle analysis data
* CSV of particle libraries

The user was expected to require the following variables in their analysis as a minimm:
* Particle size grouping classes
* Sample ID
* Input and output file locations
* Hit rate threshold for spectral matches

The expected output from the code was:
* A grouped and binned classification of polymer based upon size and polymer class
* Data exports of the processed data (see **example.R**)

## Evaluation

Due to the closed-nature of spectral libraries, it was only possible to test with the data available at the Helmholtz-Zentrum Hereon. Data was tested on a fresh install of RStudio and R v4.1.3 on a separate computer, using raw data files from the LDIR 8700.

Issue and bug tracking has been used within [GitHub](https://github.com/UtrechtUniversity/reclarify/issues) to control development and will continue to be used for issue tracking after release to the wider community. For the sake of brevity the reader is requested to review the issue history and statistics in GitHub to see development history.

## Recommendations to manufacturer

I would recommend the following amendments be made to the Agilent Clarity® software to support the further use of data produced by the system:

* Implementation of a family or grouping system (e.g. single field with a family code) in the system to alleviate the manual workload of maintaining separate spectral mappings.
* Allow spectra to be archived or deactivated without being deleted to support historical analyses. 
* Permit read-only access to spectral data library on the PC
* Allow direct integration with web based spectral libraries, such as Open Specy

These comments were submitted to Agilent Technologies, Inc. via their point of contact at the Helmholtz-Zentrum Hereon. It is hoped that these comments will be included in the development cycle for the software. 
