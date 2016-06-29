* [LOAD DATA](#LOAD DATA)
* [SHOW LOADS](#SHOW LOADS)
* [DELETE LOAD](#DELETE LOAD)

***

# LOAD DATA
### Function
 This command loads the user data in raw format to the Carbon specific data format store, this way Carbon provides good performance while querying the data.

### Syntax

  ```ruby
  LOAD DATA [LOCAL] INPATH 'folder_path' [OVERWRITE] INTO TABLE [db_name.]table_name 
              OPTIONS(property_name=property_value, ...)
  ```

**Example:**

  ```ruby
  LOAD DATA local inpath '/opt/rawdata/data.csv' INTO table carbontable
                         options('DELIMITER'=',', 'QUOTECHAR'='"',
                                 'FILEHEADER'='empno,empname,
                                  designation,doj,workgroupcategory,
                                  workgroupcategoryname,deptno,deptname,projectcode,
                                  projectjoindate,projectenddate,attendance,utilization,salary',
                                 'MULTILINE'='true', 'ESCAPECHAR'='\', 
                                 'COMPLEX_DELIMITER_LEVEL_1'='$', 
                                 'COMPLEX_DELIMITER_LEVEL_2'=':',
                                 'LOCAL_DICTIONARY_PATH'='/opt/localdictionary/',
                                 'DICTIONARY_FILE_EXTENSION'='.dictionary') 
  ```

### Parameter Description

| Parameter | Description |
| ------------- | -----|
| folder_path | Path of raw csv data folder or file. |
| db_name | Database name, if it is not specified then it uses current database. |
| table_name | The name of the table in provided database.|
 

### Usage Guideline
Following are the options that can be used in load data:
- **DELIMITER:** Delimiters and Quote Characters can be provided in the load command.
    
    ``` ruby
    OPTIONS('DELIMITER'=',' , 'QUOTECHAR'='"') 
    ```
- **QUOTECHAR:** Delimiters and Quote Characters can be provided in the load command.

    ```ruby
    OPTIONS('DELIMITER'=',' , 'QUOTECHAR'='"') 
    ```
- **FILEHEADER:** Headers can be provided in the LOAD DATA command if headers are missing in the source files.

    ```ruby
    OPTIONS('FILEHEADER'='column1,column2') 
    ```
- **MULTILINE:** CSV with new line character in quotes.

    ```ruby
    OPTIONS('MULTILINE'='true') 
    ```
- **ESCAPECHAR:** Escape char can be provided if user want strict validation of escape character on CSV.

    ```ruby
    OPTIONS('ESCAPECHAR'='\') 
    ```
- **COMPLEX_DELIMITER_LEVEL_1:** Split the complex type data column in a row (eg., a$b$c --> Array = {a,b,c}).

    ```ruby
    OPTIONS('COMPLEX_DELIMITER_LEVEL_1'='$') 
    ```
- **COMPLEX_DELIMITER_LEVEL_2:** Split the complex type nested data column in a row. Applies level_1 delimiter & applies level_2 based on complex data type (eg., a:b$c:d --> Array> = {{a,b},{c,d}}).

    ```ruby
    OPTIONS('COMPLEX_DELIMITER_LEVEL_2'=':') 
    ```
- **LOCAL_DICTIONARY_PATH:** Local dictionary files path.

    ```ruby
    OPTIONS('LOCAL_DICTIONARY_PATH'='/opt/localdictionary/') 
    ```
- **DICTIONARY_FILE_EXTENSION:** local Dictionary file extension.

    ```ruby
    OPTIONS('DICTIONARY_FILE_EXTENSION'='.dictionary') 
    ```

### Scenarios

#### Load from CSV files

To load carbon table from CSV file, use the following syntax.

  ```ruby
  LOAD DATA [LOCAL] INPATH 'folder path' [OVERWRITE] INTO TABLE tablename OPTIONS(property_name=property_value, ...)
  ```

 **Example:**
  
  ```ruby
  LOAD DATA local inpath './src/test/resources/data.csv' INTO table carbontable 
                      options('DELIMITER'=',', 'QUOTECHAR'='"', 
                              'FILEHEADER'='empno,empname,designation,doj,
                               workgroupcategory,workgroupcategoryname,
                               deptno,deptname,projectcode,projectjoindate,
                               projectenddate,attendance,utilization,salary', 
                              'MULTILINE'='true', 'ESCAPECHAR'='\', 
                              'COMPLEX_DELIMITER_LEVEL_1'='$', 'COMPLEX_DELIMITER_LEVEL_2'=':', 
                              'LOCAL_DICTIONARY_PATH'='/opt/localdictionary/','DICTIONARY_FILE_EXTENSION'
  ```
    
#### Load from Hive/Spark tables

You can transform the CSV file before loading into carbon table using following syntax:

  ```ruby
  CREATE TABLE csv_table USING com.databricks.spark.csv 
  OPTIONS (path "cars.csv", header "true", inferSchema "true");
  INSERT INTO TABLE carbon_table AS select_statement1 FROM csv_table;
  ```

* To load CSV file without header, or having a different column order.

  ```ruby
  CREATE TABLE cars (yearMade double, carMake string, carModel string, comments string) 
  USING com.databricks.spark.csv OPTIONS (path "cars.csv", header "false");
  
  INSERT INTO TABLE tablename1 AS select_statement1 FROM cars;
  ```

* To load Carbon table from Hive or SparkSQL tables.

  ```ruby
  INSERT INTO TABLE tablename1 AS select_statement1 FROM hive_tablename;
  ```

* To load Carbon table from normalized table, like a set of tables organized in star schema.

  ```ruby
  INSERT INTO TABLE tablename1 AS select_statement1 FROM (select_join_statement);
  ```

***

# SHOW LOADS
### Function
This command is to show the loads of carbon table to the user.

### Syntax

  ```ruby
  SHOW LOADS FOR TABLE [db_name.]table_name LIMIT number_of_loads;
  ```

**Example:**

  ```ruby
  SHOW LOADS FOR TABLE CarbonDatabase.CarbonTable LIMIT 2;
  ```

### Parameter Description

| Parameter | Description |
| ------------- | -----|
| db_name | Database name, if it is not specified then it uses current database. |
| table_name | The name of the table in provided database.|
| number_of_loads | limit the output to this number. |

### Usage Guideline
NA

### Scenarios
NA

***

# DELETE LOAD
### Function

This command is to delete load by using the load ID.

### Syntax

  ```ruby
  DELETE LOAD load_id1,load_id2 FROM TABLE [db_name.]table_name;
  ```

**Example:**

  ```ruby
  DELETE LOAD 0 FROM TABLE CarbonDatabase.CarbonTable;
  DELETE LOAD 0,5,8 FROM TABLE CarbonDatabase.CarbonTable;
  ```

### Parameter Description

| Parameter | Description |
| ------------- | -----|
| load_id | Load ID of the load. |
| db_name | Database name, if it is not specified then it uses current database. |
| table_name | The name of the table in provided database.|

### Usage Guideline
NA

### Scenarios
NA

***
