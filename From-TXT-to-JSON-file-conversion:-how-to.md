There must be other simpler ways to convert a text file to json format as mentioned by Hamed. However, I am comfortable with R language so this guide is based on R script.

## Required software:
* [R](https://www.r-project.org/)
* [jsonlite](https://cran.r-project.org/web/packages/jsonlite/jsonlite.pdf) package

## How to:

1) Batch all .TXT files into a .CSV file using Terminal with the following syntax and name it 'batch'   
> cat *.TXT >batch.csv   

Now the new 'batch.csv' appears in the same folder where all the .TXT files are.    
  
2) Import the content of batch.csv into a dataframe using the following function and parameters of readings. Details are described in [readme](https://github.com/nandadoes/cs-sensor-unit/blob/master/data/readme.md)
> d <- read.table("<foldername>/batch.csv", sep=",", col.names=c("id", "l", "at", "ah", "st", "sh", "ap", "v"))   

Now each line content should be stored in the frame like this:
> id            l      at     ah       st      sh     ap         v              
  012016091007  5049   21.43  75.03    21.43   96.67  1007.85    5.02            
  012016091008 10135   21.43  74.71    21.43   96.53  1007.79    5.02             
  012016091009 25958   21.43  78.87    21.43   97.37  1007.77    5.02          
  012016091010 40924   22.13  72.41    21.43   95.96  1007.97    5.03            
  012016091011 32686   22.01  71.00    21.43   96.05  1007.70    5.03
  012016091012 34830   22.17  75.15    21.43   96.13  1007.55    5.03
  012016091013 49718   21.43  80.54    21.43   96.40  1007.19    5.03
  012016091014 20661   21.43  75.84    21.43   97.37  1006.78    5.02

3)
