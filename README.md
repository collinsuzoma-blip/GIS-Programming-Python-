# GIS Programming with Python (ArcPy)

## Overview
This project demonstrates automation of geospatial workflows using Python and the ArcPy library.

## Objectives
- Automate spatial reference standardization
- Batch project multiple datasets
- Merge feature classes

## Tools
- ArcGIS Pro
- Python
- ArcPy

## Workflow
1. Inspect spatial reference of datasets
2. Define projection for undefined datasets
3. Project datasets to NAD83 UTM Zone 21N
4. Merge projected datasets into a geodatabase

## Example Script
arcpy.management.Project()

## Results
All datasets were standardized to a common coordinate system and merged into a single geospatial dataset.

## Skills Demonstrated
- Python GIS scripting
- ArcPy automation
- Batch geoprocessing
