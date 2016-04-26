### Loading from CSV files.
To load carbon table from CSV file, user firstly register a table using CSV file, and then use INSERT SELECT statement into carbon table.
```
CREATE TABLE csv_table USING com.databricks.spark.csv 
OPTIONS (path "cars.csv", header "true", inferSchema "true");

INSERT INTO TABLE carbon_table AS select_statement1 FROM csv_table;
LOAD INTO TABLE carbon_table IN PATH "csv_file_path" [DICT PATH "pre_defined_dictionary_path"]
```
User can also load CSV file without header, or having a different column order
```
CREATE TABLE cars (yearMade double, carMake string, carModel string, comments string) 
USING com.databricks.spark.csv OPTIONS (path "cars.csv", header "false");

INSERT INTO TABLE tablename1 AS select_statement1 FROM cars;
```

### Loading from Hive/Spark tables
User can use LOAD statement to load carbon table from Hive or SparkSQL tables
```
 INSERT INTO TABLE tablename1 AS select_statement1 FROM hive_tablename;
```

### Loading from normalized table.

The sources can be single CSV/table or multiple CSV/table(organized into star or snowflake).
```
INSERT INTO TABLE tablename1 AS select_statement1 FROM (select_join_statement);
```