# OFM April 1 data 
Update: Download, tidy, and export data to staging area in Elmer via R.

1. Open files: `config.R`, `run.R`
2. Follow instructions in `run.R` and run line by line where necessary.

In Elmer, you can find staged tables in `stg.ofm_apr_intercensal`, `stg.ofm_apr_postcensal`, and `stg.ofm_apr_postcensal_housing`.

3. Once staging tables have been officially incorporated to the main tables, knit the .Rmd in subfolder `process > OFM > summary` to view an html data summary of post-censal estimates in Elmer.

# CHAS data import
**CHAS_ETL.R**
This script reads CHAS data from the HUD website, downloads it, unzips it, and puts in the Elmer staging database. Prior to running the script make the following edits to the year(s) in the filenames. Visit the website to see what year ranges are available.
1. Revise line 9 `data_file_name <- '<yyyy>thru<yyyy>-140-csv.zip.zip'`. 
2. Revise line 44 `data_dict_name <- 'CHAS data dictionary <yy>-<yy>.xlsx.xlsx'`  
3. Revise line 46 `elmer_table_name <- 'chas_tbl_9_<yyyy>'`

For more information visit: https://www.huduser.gov/portal/datasets/cp.html.  

The background info is here: http://aws-linux/mediawiki/index.php/Comprehensive_Housing_Affordability_Strategy_(CHAS)

After the data has been put in the staging database, code in this directory https://github.com/psrc/housing-metrics/tree/main/process/CHAS is used to put the data into facts and dimensions and add geographic information.

## CHAS Query API
As of October 2021, the [CHAS API](https://www.huduser.gov/portal/dataset/chas-api.html) is available however Tract level data is not available. Summaries exist for the following via API:
* Nation
* State
* County
* MCD
* Place

The API allows users to query for data, equivalent to the `Query` tab on their [interface](https://www.huduser.gov/portal/datasets/cp.html). The script `CHAS_API.R` allows you to query county level summaries for the PSRC region.