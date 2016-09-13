There must be other simpler ways to convert a text file to json format as mentioned by Hamed. However, I am comfortable with R language so this guide is based on R script.

## Required software:
* R
* [jsonlite](https://cran.r-project.org/web/packages/jsonlite/jsonlite.pdf) package

## How to:

1) Batch all .TXT files into a .CSV file using Terminal with the following syntax and name it 'batch'   
> cat *.TXT >batch.csv   

Now the new 'batch.csv' appears in the same folder where all the .TXT files are.    
  
2) Import the content of batch.csv into a dataframe using the following function and parameters of readings. Details are described in [readme](https://github.com/nandadoes/cs-sensor-unit/blob/master/data/readme.md)
> d <- read.table("<foldername>/batch.csv", sep=",", col.names=c("id", "light", "airTemp", "airHum", "soilTemp", "soilHum", "airPress", "remainV"))   

3)
