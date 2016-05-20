## Use Case & Motivation :  Why introducing a new file format?
The motivation behind CarbonData is to create a single file format for all kind of query and analysis on Big Data. Existing data storage formats in Hadoop address only specific use cases requiring users to use multiple file formats for various types of queries resulting in unnecessary duplication of data. 

### High Throughput / Full Scan Query
Such queries select only a few columns with a group by clause but do not contain any filters. This results in full scan over the complete store for the selected columns.  
[[/images/format/carbon_data_full_scan.png|Full Scan Query]]

### Interactive Analysis / OLAP Style Query
These are queries which are typically fired from Interactive Analysis tools. Such queries often select a few columns but involve filters and group by on a column or a grouping expression. 
[[/images/format/carbon_data_olap_scan.png|OLAP Scan Query]]


### Random Access / Operational Query
These are queries used from operational applications and usually select all or most of the columns but do involve a large number of filters which reduce the result to a small size. Such queries generally do not involve any aggregation or group by clause.  
[[/images/format/carbon_data_random_scan.png|Random Scan Query]]

### Single Format to provide low latency response for all usecases
The main motivation behind carbon data is to provide a single storage format for all the usecases of querying big data on Hadoop. Thus CarbonData is able to converge all use-cases into a single storage format.
[[/images/format/carbon_data_motivation.png|Motivation]]


## Carbon Data File Structure
A Carbon Data file contains groups of row data called Leaf Nodes, along with all required information (schema, offsets and indices) in a file footer.

The file footer can be read once to build the indices in memory, which can be utilized for optimizing the scans and processing for all subsequent queries.

Each Leaf node in the file is further divided into chunks of data called Data Chunks. Each data chunk is organized either in columnar format or row format, and stores the data of either a single column or a set of columns. All leaf nodes in one file contain the same number of type of Data Chunks.
[[/images/format/carbon_data_file_structure_new.png|Carbon File Structure]]
Each Data Chunk contains multiple groups of data called as Pages. There are three types of pages.
* Data Page: Contains the encoded data of a column/group of columns.
* Row ID Page (optional): Contains the row id mappings used when the Data Page is stored as an inverted index.
* RLE Page (optional): Contains additional metadata used when the Data Page in RLE coded.


## File Format

[[/images/format/carbon_data_format_new.png|Carbon File Format]]