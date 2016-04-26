### Load from CSV files
To load carbon table from CSV file, user use following syntax. 
```
LOAD INTO TABLE carbon_table IN PATH "csv_file_path" [DICT PATH "pre_defined_dictionary_path"]
```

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

### Load from Hive/Spark tables
To load carbon table from Hive or SparkSQL tables
```
 INSERT INTO TABLE tablename1 AS select_statement1 FROM hive_tablename;
```

To load carbon table from normalized table, like a set of tables organized in star schema
```
INSERT INTO TABLE tablename1 AS select_statement1 FROM (select_join_statement);
```