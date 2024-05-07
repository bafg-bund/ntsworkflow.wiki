# ntsworkflow Wiki

## Introduction

ntsworkflow is a package for non-target processing of high resolution, liquid chromatography coupled mass spectrometry data (LC-HRMS(/MS)). Developed started at the Federal Institute of Hydrology and the main use of ntsworkflow is for the analysis of water and extracts from natural water (e.g. rivers) and technical water systems (e.g. wastewater treatment plants).

ntsworkflow uses `xcms` and `mzR` for reading measurement files, `shiny` for visualizing results and has many other dependancies. It is a workflow that brings together different pre-existing software and is geared towards environmental water analysis and designed for processing large datasets of 100s of measurement files. It was developed on Centos Linux and has been tested on Ubuntu.

Typically, ntsworkflow is used in conjunction with RStudio. The initial „pre-processing“ is carried out with ntsworkflow and further, more specialized analysis is carried out in R.

### Structure of ntsworkflow

The processing is separated into two sections, one for library screening (known as *dbas* for database assisted screening) and an screening for unknowns (called peak-picking). The two sections are separate processing workflows and have different user interfaces.

#### Library screening
For this type of processing the software uses a [compound library](https://github.com/bafg-bund/ntsworkflow/wiki/Spectral-library) with spectra and retention times and passes over the measurement files looking for matches with the compound library (within user-defined tolerances). Unknown signals, i.e. without a library match, are ignored. [See page Library Screening](https://github.com/bafg-bund/ntsworkflow/wiki/Library-screening).

#### Screening for unknowns
With this processing type, all signals are searched for chromatographic peaks and these are grouped across samples (alignment). This workflow is known as peak-picking and is accessed via the console command `runPeakPicking()`. The detected peaks (known as features) can be annotated after peak-picking by using the same [compound library](https://github.com/bafg-bund/ntsworkflow/wiki/Spectral-library) used in the library screening section. [See page Screening For Unknowns](https://github.com/bafg-bund/ntsworkflow/wiki/Screening-for-Unknowns)

