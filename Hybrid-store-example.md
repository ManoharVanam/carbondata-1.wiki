Create table with High cardinality dimension.
==================================
create cube highcardinality dimensions(column1 string,column2 string,column3 string,column4 string,column5 string, column6 string,column7 string,column8 string,column9 string,column10 string) measures(measure1 numeric,measure2 numeric,measure3 numeric,measure4 numeric) OPTIONS (**HIGH_CARDINALITY_DIMS(column10)**,PARTITIONER [CLASS = 'com.huawei.datasight.molap.partition.api.impl.SampleDataPartitionerImpl' columns= (column1) PARTITION_COUNT=1])
-----No change in load data command

Create table with hybrid store
==================================
create cube hybridstore dimensions(column1 string in row,column2 string IN ROW,column3 string,column4 string in row,column5 string, column6 string,column7 string,column8 string,column9 string,column10 string) measures(measure1 numeric,measure2 numeric,measure3 numeric,measure4 numeric) OPTIONS (HIGH_CARDINALITY_DIMS(column10),PARTITIONER [CLASS = 'com.huawei.datasight.molap.partition.api.impl.SampleDataPartitionerImpl' columns= (column1) PARTITION_COUNT=1])

"in row" at end of column is used to represent row store
--------------- No change in data load command.