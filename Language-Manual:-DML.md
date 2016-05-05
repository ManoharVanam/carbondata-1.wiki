### Load from CSV files
To load carbon table from CSV file, user use following syntax. 
```
LOAD DATA [LOCAL] INPATH 'folder path' [OVERWRITE] INTO TABLE tablename OPTIONS(property_name=property_value, ...)
```
Example : 
```
LOAD DATA local inpath './src/test/resources/data.csv' INTO table carbontable 
        options('DELIMITER'=',', 'QUOTECHAR'='"', 
                 'FILEHEADER'='empno,empname,designation,doj,workgroupcategory,workgroupcategoryname,deptno,deptname,projectcode,projectjoindate,projectenddate,attendance,utilization,salary', 
                 'MULTILINE'='true', 'ESCAPECHAR'='\', 'COMPLEX_DELIMITER_LEVEL_1'='$', 'COMPLEX_DELIMITER_LEVEL_2'=':', 
                 'LOCAL_DICTIONARY_PATH'='/opt/localdictionary/','DICTIONARY_FILE_EXTENSION'='.dictionary') 
```

OPTIONS description: 

* **DELIMITER**
Delimiters and Quote Characters can be provided in the load command.
```
OPTIONS('DELIMITER'=',' , 'QUOTECHAR'='"') 
```

* **QUOTECHAR**
Delimiters and Quote Characters can be provided in the load command.
```
OPTIONS('DELIMITER'=',' , 'QUOTECHAR'='"') 
```
* **FILEHEADER**
Headers can be provided in the LOAD DATA command if headers are missing in the source files.
```
OPTIONS('FILEHEADER'='column1,column2') 
```
* **MULTILINE**
CSV with new line character in quotes
``` 
OPTIONS('MULTILINE'='true') 
```
* **ESCAPECHAR**
Escape char can be provided if user want strict validation of escape character on csv 
```
OPTIONS('ESCAPECHAR'='\') 
```
* **COMPLEX_DELIMITER_LEVEL_1**
Split the complex type data column in a row (eg., a$b$c --> Array<String> = {a,b,c}) 
```
OPTIONS('COMPLEX_DELIMITER_LEVEL_1'='$') 
```
* **COMPLEX_DELIMITER_LEVEL_2**
Split the complex type nested data column in a row. Applies level_1 delimiter & applies level_2 based on complex data type (eg., a:b$c:d --> Array<Struct<firstname String, lastname String>> = {{a,b},{c,d}}) 
```
OPTIONS('COMPLEX_DELIMITER_LEVEL_2'=':') 
```
* **LOCAL_DICTIONARY_PATH**
Local dictionary files path 
```
OPTIONS('LOCAL_DICTIONARY_PATH'='/opt/localdictionary/') 
```
* **DICTIONARY_FILE_EXTENSION**
local Dictionary file extension 
```
OPTIONS('DICTIONARY_FILE_EXTENSION'='.dictionary') 
```

### Load from Hive/Spark tables
User can transform the CSV file before loading into carbon table using following syntax
```
CREATE TABLE csv_table USING com.databricks.spark.csv 
OPTIONS (path "cars.csv", header "true", inferSchema "true");

INSERT INTO TABLE carbon_table AS select_statement1 FROM csv_table;
```

To load CSV file without header, or having a different column order
```
CREATE TABLE cars (yearMade double, carMake string, carModel string, comments string) 
USING com.databricks.spark.csv OPTIONS (path "cars.csv", header "false");

INSERT INTO TABLE tablename1 AS select_statement1 FROM cars;
```

To load carbon table from Hive or SparkSQL tables
```
 INSERT INTO TABLE tablename1 AS select_statement1 FROM hive_tablename;
```

To load carbon table from normalized table, like a set of tables organized in star schema
```
INSERT INTO TABLE tablename1 AS select_statement1 FROM (select_join_statement);
```