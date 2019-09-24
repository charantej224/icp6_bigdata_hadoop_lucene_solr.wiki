Working with Schema files:
solrctl instancedir --generate  /tmp/films
solrctl instancedir --create films /tmp/films
solrctl collection --create films

gedit /tmp/films/conf/schema.xml

Inorder to re-load post the change of the configuration -   
solrctl collection --reload films
Schema images:
1. Book Schema - No changes required
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/schemas/books_schema.JPG)  
2. Films Schema - No Changed required, but changed in data set
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/schemas/films_schema.JPG)  
3. Films Schema - Changes required, and reload option required.
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/schemas/films_schema_reload.JPG)  

Execute any 5 queries on the given on each dataset:
1. Film DatasetDataset:   
https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv
* Fuzzy Logic  
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Films/1_Fuzzy_logic.JPG)  
* Wild Card Logic
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Films/2_wildcard.JPG)  
* Exact Match
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Films/3_exactmatch.JPG)  
* Sort by Name
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Films/4_sort_name.JPG)  
* Limiting Columns for display
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Films/5_limited_columns.JPG)  
2. Books DatasetDataset:  
 https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv
* books with scifi
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Books/1_books-scifi.PNG)  
* books with author
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Books/2_books_Price%206%20to%208%20and%20author%20issac.PNG)  
* wild card with George as Author
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Books/3_books_author%20george.PNG) 
* Proximity 
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Books/4_books_Proximity.PNG)  
* exact match
![](https://github.com/charantej224/icp6_bigdata_hadoop_lucene_solr/blob/master/images/Books/5_book.JPG)

