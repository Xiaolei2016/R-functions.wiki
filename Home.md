# **R-functions**
## Get or Set work folder path
```
# get work folder path
getwd()

# set work folder path
setwd("C:/tmp/IR")
```
## Read file in R
```
# read the file directly if the file has already in the work folder path
data <- read.table("textfile.txt", header=FALSE, quote = "", sep="\n")

# read the file
data <- read.csv(file="c:/csvfile.csv", header=TRUE, sep=",")
```
## Transforming Text
```
library(tm)  
corpus <- Corpus(VectorSource(data))
```
## Pre-processing data
```
# tolower: convert text to lower case
cleanData <- tm_map(corpus, tolower)

# removePunctuation: remove punctuation symbols
cleanData  <- tm_map(cleanData , removePunctuation)

# removeWords: remove words like stopwords
cleanData <- tm_map(cleanData, removeWords, stopwords("english"))

# stemDocument: stem Document
cleanData <- tm_map(cleanData, stemDocument, language = "english")

# stripWhitespace: eliminate extra white-spaces
cleanData <- tm_map(cleanData, stripWhitespace)

# removeNumber: remove numbers
cleanData <- tm_map(cleanData, removeNumbers)
```
## Matrix with documents and terms
```
# matrix with documents as rows and terms as columns for the pre-processed data
dtm <- DocumentTermMatrix(cleanData)

# matrix with terms as rows and documents as columns for the pre-processed data
tdm <- TermDocumentMatrix(cleanData)
```
## tf-idf
```
# tf-idf
dtm_tfidf <- weightTfIdf(dtm)
```
## Calculate distance for documents
```
# method can be one of "euclidean", "maximum", "manhattan", "canberra", "binary" or "minkowski"
d_distance <- dist(dtm_tfidf,method = "euclidean")
```
## Cluster documents by using KMeans algorithm
```
# get clusters by using kmeans algorithm
results <- kmeans(d_distance, 3)
```
## Calculate similarity (cosine similarity or jaccard similarity)
```
# calculate cosine similarity for all documents
cos_sim = sim2(as.matrix(new_dtm_tfidf), method = "cosine")

# calculate cosine similarity for all documents
jac_sim = sim2(sparse_matrices, method = "jaccard", norm = "l2")
```
