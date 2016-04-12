## Motivation
The Caron Data file format provides a highly efficient way to store structured data. It was designed to overcome limitations of the other Hadoop file formats. Using Carbon Data files improves performance of big data query engines by reducing the I/O scans to the mininum and reducing the CPU required for computation on the data.

Carbon Data is designed from ground up with efficient indexing in mind, and uses multi-level indices to narrow down the data chunks to be read for any query improving the performance several folds. 

Carbon Data is designed to support very efficient compression and encoding schemes. Unlike other file formats Carbon can support global encoding with actionable compression across data files which opens up the opportunity for query engines to perform all processing on compressed/encoded data without having to convert the data. This improves the processing speed, especially for analytical queries. The data can be converted back to the user readable format just before returning the results to the user.

Carbon Data is designed with various types of usecases in mind and provides flexible storage options. Data can be stored in completely columnar or row based formats or even in a mix of columnar and row based hybrid format.

## Carbon Data File Structure
A Carbon Data file contains groups of row data called Leaf Nodes, along with all required information (schema, offsets and indices) in a file footer.

The file footer can be read once to build the indices in memory, which can be utilized for optimizing the scans and processing for all subsequent queries.

Each Leaf node in the file is further divided into chunks of data called Data Chunks. Each data chunk is organized either in columnar format or row format, and stores the data of either a single column or a set of columns. All leaf nodes in one file contain the same number of type of Data Chunks.
[[https://github.com/Vimal-Das/carbondata/blob/wiki/format/carbon_data_file_structure.png|Carbon File Structure]]
Each Data Chunk contains multiple groups of data called as Pages. There are three types of pages.
* Data Page: Contains the encoded data of a column/group of columns.
* Row ID Page (optional): Contains the row id mappings used when the Data Page is stored as an inverted index.
* RLE Page (optional): Contains additional metadata used when the Data Page in RLE coded.

## Unit of parallelization
* Map/Reduce: File/Leaf node
* I/O: Data Chunk
* Encoding/Compression: Data Chunk

## File Format
This file and the thrift definition should be read together to understand the format.
`````
<Data Chunk 1 - Leaf Node 1>
<Data Chunk 2 - Leaf Node 1>
...
<Data Chunk N - Leaf Node 1>
<Data Chunk 1 - Leaf Node 2>
<Data Chunk 2 - Leaf Node 2>
...
<Data Chunk N - Leaf Node 2>
...
<Data Chunk 1 - Leaf Node M>
<Data Chunk 2 - Leaf Node M>
...
<Data Chunk N - Leaf Node M>
File Metadata
4-byte length in bytes of file metadata
`````
In the above example, there are N columns in this table, split into M leaf nodes. The file metadata contains the locations of all the data chunk start locations. More details on what is contained in the metadata can be found in the thrift files.

Metadata is written after the data to allow for single pass writing.

Readers are expected to first read the file metadata to find all the data chunk they are interested in. The data chunks should then be read sequentially.
[[https://github.com/Vimal-Das/carbondata/blob/wiki/format/carbon_data_format.png|Carbon File Format]]