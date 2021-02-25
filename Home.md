
Welcome to my journal!

### Entry 1: Account set up

- I set up by course github account and joined the course organization.
- I installed Docker on my desktop.
- I created a new image and container from the BCB420 Dockerfile using the command 
```
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```


### Entry 2: Assignment one
Objective: To find an expression dataset, clean, normalize, map identifiers and interpret the result.

Time estimate: 10 hrs, Time taken: 18 , Date started: 17-2-2021, Date ended: 23-2-2021

- I chose a data set related to COVID-19 because it is relevant and interesting. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE151879
- I read the paper associated with the data set to understand the experiment. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7685325/pdf/nihpp-rs94634v1.pdf
- I encountered a problem downloading Geo datasets using "getSQLiteFile()" so I used "system("wget http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz")" instead and that took a long time to download.
- I found no duplicates in my dataset although there are 57916 rows. Something is weird.
- Filtered by cpms then found no duplicates so maybe they were filtered out in the process.
- My dataset had no gene names so I mapped ids to hgnc symbols.
- Merging the id conversion data frame with the filtered data frame took forever so I changed them to data.table then merged again. Much faster.
- After mapping, I found 253 missing ids. Not sure what to do. Asked prof and waiting for a response.
- I chose normalization by distribution using TMM because it adjusts for both library size and library composition.
- The box plots and density graphs of before and after normalization look very similar but the normalized one is slightly better.
- Cleaning the notebook and organizing the workflow
- Final submission: https://github.com/bcb420-2021/Khaled_Elemam/blob/main/A1.html
- Docker command works successfully outputting the HTML file
- Next Step: Differential expression analysis 

### Entry 3: Lecture 6 homework
- I struggled to find a gene annotation resource that has an annotation data set for multiple genes other than GO.
- I found this resource online but after downloading some files I do not understand what is presented in them. http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/
- I found an annotation dataset for the human tumor protein p53 on NCBI. https://www.ncbi.nlm.nih.gov/gene?Db=gene&Cmd=DetailsSearch&Term=7157
- I downloaded the dataset and to provides useful information for gene location, protein length etc.
- I do not know where to find datasets. I spent quite some time on google but my searches did not lead me somewhere useful.