Welcome to my journal!

## Entry 1: Account set up

- I set up by course GitHub account and joined the course organization.
- I installed Docker on my desktop.
- I created a new image and container from the BCB420 Dockerfile using the command 
```
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```


## Entry 2: Assignment 1
Objective: To find an expression dataset, clean, normalize, map identifiers and interpret the result.

Time estimate: 10 hrs, Time taken: 18 hrs, Date started: 17-2-2021, Date ended: 23-2-2021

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

## Entry 3: Lecture 6 homework
Edit(7-3-2021): Date: 24-2-2021. Took me over an hour.
- I struggled to find a gene annotation resource that has an annotation data set for multiple genes other than GO.
- I found this resource online form the UCSC genome annotation database but after downloading some files I do not understand what is presented in them. http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/
- I found an annotation dataset for the human tumor protein p53 on NCBI. https://www.ncbi.nlm.nih.gov/gene?Db=gene&Cmd=DetailsSearch&Term=7157
- I downloaded the dataset and to provides useful information for gene location, protein length etc.
- I do not know where to find datasets. I spent quite some time on google but my searches did not lead me somewhere useful.
- Edit: after watching lecture 7 I saw that a large number of databases exist. I am surprised I could not find any using google search for annotation datasets/databases. I think I did not quite understand what is mean by an annotation dataset. Examples: TCGA, KEGG, PDB.

## Entry 4: Lecture 7 homework
Objective: To get familiar with g:profiler.

Time estimate: 30 min, Time taken: 45m min , Date started: 7-3-2021, Date ended: 7-3-2021

- I ran the query using the provided gene list and the parameters.
1.  What is the top term returned in each data source?
- G0: immune system process GO:0002376, Reactome: Immune system REAC:R-HSA-168256, WikiPathways: Allograft Rejection WP:WP2328
2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
- Looking at the T column, GO: 2657 genes. Reactome: 2116 genes,  WikiPathways: 89 genes.
3.  How many genes from our query are found in the above genesets?
- Looking at the T intersection Q column, GO: 288 genes. Reactome: 222 genes,  WikiPathways: 33 genes.
4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
- The top term for Go and Reactome changed but for WikiPathways it stayed the same.
5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
- 4 subtypes from this paper https://clincancerres.aacrjournals.org/content/clincanres/24/20/5037.full.pdf . There are quite a few terms associated with proliferation in the GO table so my best guess is: proliferative subtype.
6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler
- Filter using 5-200 genes does not show any terms associated with TFEC. Going back to the original filter I found the term positive regulation of biological process GO:0048518 on the first page of the results. I also found some more terms when I skimmed through the rest of the pages in the GO table.

## Entry 5: Assignment 2
Objective: 
To take the normalized expression data that was created in Assignment #1 and rank the genes according to differential expression. Then perform thresholded over-representation analysis to highlight dominant themes in the top set of genes.

Time estimate: 8 hrs, Time taken: 18 hrs, Date started: 21-3-2021, Date ended: 22-3-2021

- I got the normalized data by running the code from A1.
- I realized by normalized data is missing the mapped identifiers, I have to fix that before I continue
- Now, I calculate the dispersion before doing the differential expression analysis.
- BCV plot looks fine
-I have a problem with the "Cairo" package when I load ComplexHeatMap, I had to download XQuartz for it work.
- To make an MA plot, it took me a while to figure out. EdgeR documentation helped me.
- After some googling, volcano plots show the statistically significant changes in expression while MA only show changes without considering p values.
- Wokrflow for DE analysis so far: normalized data -> dispersion -> calculate differential expression (I used edgeR with QuasiLikeklihood model)-> correct p-values for multiple hypothesis testing (here using Benjamni - hochberg in edgeR) -> MA/Volcano plot to visualize DE genes -> heatmap for tophits.
- I created threshold genes lists: all genes ranked, upregulated, downregulated.
- I tried g:Profiler with my upregulated genes "all results" checked but it gave me a JSON parse error because my input is too large. As per the error's suggestion, I chose "no evidence code".
- I also got Ensemble ID's with different GO annotations, I chose the ones with most GO annotations.
- After running g:Profiler with upregulated, downregulated and all genes, I got interesting results.
- I took screenshots of all the results from g:Profiler and put it in the report
- I cleaned and organized all the code and answered the required questions.
- Final submission: https://github.com/bcb420-2021/Khaled_Elemam/blob/main/A2.html
- Docker command works successfully outputting the HTML file
```
docker run --rm -it -v "/Users/khaledelemam/Documents/BCB420":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2.Rmd',output_file='/home/rstudio/projects/A2.html')" > processing_output_filename

```
- Next Step: Network analysis

## Entry 6: Lecture 10 homework
Objective: To practice using GSEA.

Time estimate: 1 hr, Time taken: 2.5 , Date started: 3-4-2021, Date ended: 4-4-2021

- Following this tutorial https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html
- Download the GSEA desktop app.
- I downloaded the genesets using this command below from the lecture.
```
#install required R and bioconductor packages
tryCatch(expr = { library("RCurl")}, 
         error = function(e) {  install.packages("RCurl")}, 
         finally = library("RCurl"))


gmt_url <- "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"

filenames <- getURL(gmt_url)
tc <- textConnection(filenames)
contents <- readLines(tc)
close(tc)

rx <- gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)", contents, perl = TRUE)
gmt_file <- unlist(regmatches(contents, rx))
#dest_gmt_file <- file.path(data_dir,gmt_file)

download.file(paste(gmt_url, gmt_file, sep = ""), "gmt_file")
```
- I downloaded the mesenchymal vs immuno rank file from github and saved it as .rnk (important for GSEA to work)
- I did not quite follow how to use R for GSEA from the tutorial in step 1 so I used the java app instead
- I found this paper helpful https://www.biorxiv.org/content/10.1101/232835v1.full
- Load gmt file and rank file
- Parameters: permutations:1000, max size: 200, min size: 15, no collapse

1. Explain the reasons for using each of the above parameters.
- Dropping max size to 200 because very large pathways don't offer much insight into the genes.

2.

Top Geneset for Mesenchymal subtype: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

- P-value: 0
- ES: 0.8635254
- NES: 2.5541646
- FDR: 0
- Number of genes in leading-edge: 82
- Top gene: FBN1

Top Geneset for Immunoreactive subtype: HALLMARK_INTERFERON_ALPHA_RESPONSE

- P-value: 0
- ES: -0.85694104
- NES: -2.9509125
- FDR: 0
- Number of genes in leading-edge: 58
- Top gene: SAMD9

## Entry 7: Assignment 3
Objective: 
To take the ranked data that was created in Assignment #2 and perform non-thresholded pathway analysis. Then summarize and visualize the results using Cytoscape and the Enrichment map pipeline.

Time estimate: 10 hrs, Time taken: 16 hrs , Date started: 5-4-2021, Date ended: 6-4-2021

- First step is to perform a non-threshold analysis using GSEA. This should be similar to the last homework assignment.
- I get "Bad rnk file format exception - expected 2 fields but got: 1" when I upload. my rnk file in GSEA, I suspect it is because I have "blank" gene names in my file. I will filter them out and try again.
- Filtering fixed the error. Now run GSEA with Bader lab geneset obtained from hw assignment and my rank file.
- GSEA ran successfully and the results support my A2 results.
- Finished interpretation of results. Now onto Cytoscape.
- Following instructions in this paper to generate an enrichment map. https://www.nature.com/articles/s41596-018-0103-9
- Tried different FDR q value cutoffs. 0.05 seems the best.
- Define major biological themes using the Autoannotate app.
- Select top pathways and create a subnetwork for better visualization.
- Every time I click show legend the app crashes.(fixed by minimizing view)
- Finished Cytoscape section. Now onto post-analysis
- This tutorial was helpful https://cytoscape.org/cytoscape-tutorials/protocols/wikipathways-app/#/2
- Organizing notebook.
- Docker command runs successfully.
- It took me a while to understand Cytoscape and use it but it was very fun!
- Final submission: https://github.com/bcb420-2021/Khaled_Elemam/blob/main/A3.html
- Course is done!
