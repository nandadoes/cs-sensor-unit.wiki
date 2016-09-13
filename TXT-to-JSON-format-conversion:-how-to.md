As mentioned by Hamed there must be many simpler ways to convert a text file to json format. However, I am comfortable with R language so this guide is based on the R script I used.

## Required software:
* [R](https://www.r-project.org/)
* [jsonlite](https://cran.r-project.org/web/packages/jsonlite/jsonlite.pdf) package

## How to:

1) Batch all .TXT files into a .CSV file using Terminal with the following syntax and name it 'batch'   
> cat *.TXT >batch.csv   

Now the new 'batch.csv' appears in the same folder where all the .TXT files are e.g. SEEDS01.    
  
2) Import the content of batch.csv into a dataframe using the following function and parameters of the readings. Details are described in [readme](https://github.com/nandadoes/cs-sensor-unit/blob/master/data/readme.md)
> d <- read.table("SEEDS01/batch.csv", sep=",", col.names=c("id", "light", "airTemp", "airHum", "soilTemp", "soilHum", "airPress", "remainV"))   

Now each line content should be stored in the frame like this:
> .....          
  012016091007  5049   21.43  75.03    21.43   96.67  1007.85    5.02            
  012016091008 10135   21.43  74.71    21.43   96.53  1007.79    5.02             
  012016091009 25958   21.43  78.87    21.43   97.37  1007.77    5.02          
  012016091010 40924   22.13  72.41    21.43   95.96  1007.97    5.03            
  .....

3) Export to JSON format using jsonlite library
> write(json_data, "seeds01.json")

R script can be downloaded from [export_json.R](https://github.com/nandadoes/cs-sensor-unit/blob/master/data/export_json.R)
