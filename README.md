# Wildfire-Susceptibility-Prediction
Develop a geospatial ML model to classify wildfire susceptibility across California based on land-use / land-cover classification, climate conditions, topography, and vegetation.
***
CAL FIRE perimeters GeoJSON, SNC Boundary ShapeFile, and FBFM40 GeoTIFF have been downloaded directly from source sites and are not stored in this repository.
- CAL FIRE perimters can be installed here: [CAL FIRE](https://www.google.com/url?q=https%3A%2F%2Fgis.data.ca.gov%2Fdatasets%2FCALFIRE-Forestry%3A%3Acalifornia-fire-perimeters-all)
- SNC Boundary ShapeFile can be installed here: [SNC Boundary](https://www.google.com/url?q=https%3A%2F%2Fgis.data.ca.gov%2Fdatasets%2F727b3cc24f8549759fe946a298dc3a20_0%2Fabout)
- The 2025 FBFM40 raster can be installed here: [FBBFM40](https://www.google.com/url?q=https%3A%2F%2Fwww.landfire.gov%2F)

Files must be downloaded prior to running the "dateCleanup" script. Paths to each file must also be updated in the script for each user based off folder structures. The script outputs a clean geoPackage.

The geoPackage out directory must be updated prior to running. This path should be placed into the "randomForestRegression" Jupyter Notebook to load in the cleaned data frame for analysis.
***
#### Full methodology and analysis is reported in the [projectReport.pdf](https://github.com/gspru/Wildfire-Susceptibility-Prediction/blob/main/projectReport.pdf)
