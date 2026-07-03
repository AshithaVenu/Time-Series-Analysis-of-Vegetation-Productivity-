# Time-Series Analysis of Vegetation Productivity and Precipitation

This repository contains two Jupyter notebooks developed as part of a Satellite Remote Sensing project. The notebooks demonstrate the processing, analysis, and visualization of climate and vegetation datasets using Python.

## Project Overview

The project focuses on analyzing long-term environmental datasets through climate and remote sensing data. It includes precipitation analysis using NetCDF datasets and visualization of vegetation productivity using TIMESAT raster outputs. The workflows demonstrate common geospatial data processing and time-series analysis techniques used in environmental and remote sensing applications.

## Repository Contents

### **1. Precipitation Analysis (`precipitationtimeseries.ipynb`)**

This notebook processes gridded precipitation data stored in NetCDF format. It computes annual precipitation totals for the period **2001–2021**, performs statistical analysis, and visualizes the results using spatial maps and annual trend plots.

**Key Tasks**
- Load and process NetCDF precipitation data
- Clip the dataset to the study region
- Calculate annual precipitation totals
- Generate spatial precipitation maps
- Plot annual precipitation trends



### **2. TIMESAT Animation (`smallintegral_animation.ipynb`)**

This notebook processes annual TIMESAT raster (`.RST`) files and creates an animated visualization of the **Small Integral (INTS)** parameter, illustrating changes in vegetation productivity from **2002–2020**.

**Key Tasks**
- Read annual TIMESAT raster files
- Process vegetation productivity data
- Visualize annual raster outputs
- Generate an animated GIF for temporal analysis


## Requirements

Install the required Python packages before running the notebooks:

```bash
pip install xarray rioxarray geopandas rasterio imageio pillow cartopy matplotlib numpy pandas shapely
```
