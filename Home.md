# ntsworkflow Wiki

## Topics
* [[Spectral library for screening]]


## Introduction

ntsworkflow is a package for non-target processing of high resolution, liquid chromatography coupled mass spectrometry data (LC-HRMS(/MS)). Developed started at the Federal Institute of Hydrology and the main use of ntsworkflow is for the analysis of water and extracts from natural water (e.g. rivers) and technical water systems (e.g. wastewater treatment plants).

ntsworkflow uses `xcms` and `mzR` for reading measurement files, `shiny` for visualizing results and has many other dependancies. It is a workflow that brings together different pre-existing software and is geared towards environmental water analysis and designed for processing large datasets of 100s of measurement files. It was developed on Centos Linux and has been tested on Ubuntu.

Typically, ntsworkflow is used in conjunction with RStudio. The initial „pre-processing“ is carried out with ntsworkflow and further, more specialized analysis is carried out in R.

### Structure of ntsworkflow

The processing is separated into two


