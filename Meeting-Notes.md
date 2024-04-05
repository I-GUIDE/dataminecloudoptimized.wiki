## 02/23/24

### Michael
* Presented results for chunking and querying performance for AORC data for 2016.
* There are diminishing returns beyond a particular chunk size.
* Suggested using more hydrology-specific chunking parameters: 
* week, two weeks for extreme events
* month, year for general querying
* for the spatial dimension, suggest looking at hydrologic units (HUCs)
* refer to Irene's Jupyter notebook: https://github.com/CUAHSI/notebooks/blob/main/aorc/benchmarking-aorc-zarr-refactored.ipynb 

### Tristie
* Looking into compressing the output data
* Irene suggested to consider the newly published forcing & output datasets on AWS: https://noaa-nwm-retrospective-3-0-pds.s3.amazonaws.com/index.html
* Run code to read the metadata of these zarr files and figure out what chunking sizes have been used here
*Update week February 26- March 1st went over files Irene suggested. Next will work on reading the codes into jupyter notebook

### Arnav
* Looking into efficient chunking schemes for point data
* Pushed point data chunking script to the repo
* Trying to verify if code works as intended and setting up slurm script
* Want to identify more test cases and schemas
* Abstraction is set up so I just need to modify my "tests" and "chunkSchemas" from now on

## 22/03/2024

### Michael
* Finished looking through Github repositories and articles.
* Implemented more hydrology-specific temporal and spatial measures for chunking schemes.
* Working on ramping up to half of the fully available data set.
* Encouraging the rest of the team to put their findings in a Jupyter notebook for easier documentation.

## 03/29/24

### Michael
* Did benchmarking for day, month, year; for spatial - did rough lat-lon & units of area
* Plan to put all the benchmarking results in a single notebook to make it easy to visualize
* Irene will send bounding boxes for medium, large size domains
* Goal: Optimal chunking schemes for hydrologic domains

### Arnav
* Looking into point data, comparing against chunking strategies gridded data techniques
* Using CHRTOUT data
* temporal chunks, velocity(?)
* measuring time for chunking
* Goal: Identify optimal chunking scheme for point data

### Tristie
* Have been trying to learn how to compress a dataset
* Would like to have a successful chunking scheme, not sure why it does not work on my end (can load datasets, but cannot extract data)

## 04/5/24

### Tristie
* Want to look into the downloading speed Irene suggested from the s3 bucket
* Work for this week:
  * Comparing chunking schemes used in the newest AWS S3 bucket versus the one developed by Michael
  * Download a month's data (Zarr files) from AWS and compare the benchmarking performance (using Michael's benchmarking code) for the two sets of files - here we are comparing how the difference in the chunk sizes affects the benchmarking results
  * Then compare the difference between having the data on AWS versus locally on Anvil - here we are using the same dataset for both cases