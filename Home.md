Working with Schema files:
solrctl instancedir --generate  /tmp/films
solrctl instancedir --create films /tmp/films
solrctl collection --create films

gedit /tmp/films/conf/schema.xml

Inorder to re-load post the change of the configuration -   
solrctl collection --reload films

Execute any 5 queries on the given on each dataset:
1. Film DatasetDataset:   
https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv
2. Books DatasetDataset:  
 https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv
