
* [CREATE TABLE](#CREATE TABLE)
* [SHOW TABLE](#SHOW TABLE)
* [DROP TABLE](#DROP TABLE)

***


# CREATE TABLE
### Function
This command can be used to create carbon table by specifying the list of fields along with the table properties.

### Syntax

  ```ruby
  CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
               [(col_name data_type [COMMENT col_comment], ...)]
               [COMMENT table_comment]
         STORED BY 'org.apache.carbondata.format'
               [TBLPROPERTIES (property_name=property_value, ...)]
               // All Carbon's additional table options will go into properties
  ```
     
**Example:**

  ```ruby
  CREATE TABLE IF NOT EXISTS productSchema.productSalesTable (
                  productNumber Integer,
                  productName String, 
                  storeCity String, 
                  storeProvince String, 
                  productCategory String, 
                  productBatch String,
                  saleQuantity Integer,
                  revenue Integer)
       COMMENT 'This table is to represent product sales information'
       STORED BY 'org.apache.carbondata.format' 
       TBLPROPERTIES ('COLUMN_GROUPS'='(productName,productCategory)',
                     'DICTIONARY_EXCLUDE'='productName',
                     'DICTIONARY_INCLUDE'='productNumber')
  ```

### Parameter Description

| Parameter | Description |
| ------------- | -----|
| db_name | Name of the Database. Database name should consist of Alphanumeric characters and underscore(_) special character. |
| field_list | Comma separated List of fields with data type. The field names should consist of Alphanumeric characters and underscore(_) special character.|
|table_name | The name of the table in Database. Table Name should consist of Alphanumeric characters and underscore(_) special character. |
| STORED BY | "org.apache.carbondata.format", identifies and creates carbon table. |
| TBLPROPERTIES | List of carbon table properties. |

### Usage Guideline
Following are the table properties usage.

 - **Dictionary Encoding Configuration**

   By Default dictionary encoding will be enabled for String, timestamp, struct, and array columns, and disabled for non-other columns. User can include and exclude columns for dictionary encoding. By default all string columns are encoded using dictionary. 

  ```ruby
  TBLPROPERTIES ("DICTIONARY_EXCLUDE"="column1, column2") 
  TBLPROPERTIES ("DICTIONARY_INCLUDE"="column1, column2") 
  ```
Here, DICTIONARY_EXCLUDE will exclude dictionary creation. This is applicable for high-cardinality columns and is a optional parameter. DICTIONARY_INCLUDE will generate dictionary for the columns specified in the list.

 - **Row/Column Format Configuration**

   Column groups with more than one column are stored in row format, instead of columnar format. By default, each column is a separate column group.

  ```ruby
  TBLPROPERTIES ("COLUMN_GROUPS"="(column1,column3),(Column4,Column5,Column6)") 
  ```

### Scenarios
#### Create table by specifying schema

 The create table command is same as the Hive DDL. The Carbon's extra configurations are given as table properties.

  ```ruby
  CREATE TABLE [IF NOT EXISTS] [db_name.]table_name
               [(col_name data_type [COMMENT col_comment], ...)]
               [COMMENT table_comment]
               [PARTITIONED BY (col_name data_type [COMMENT col_comment], ...)]
         STORED BY ‘org.carbondata.hive.CarbonHanlder’
               [TBLPROPERTIES (property_name=property_value, ...)]    
  ```

#### Create table by infer schema from a given table

  ```ruby
  CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
               [COMMENT table_comment]
         STORED BY ‘org.carbondata.hive.CarbonHandler’
  ```

   [LIKE another_table_name] means it will create a table using the schema of another_table. For example, user can create a table t1 from a CSV file, and use t1 in LIKE clause to create carbon table, then carbon table will infer the schema using this CSV file.

  ```ruby
  CREATE AGGREGATETABLE column1, column2, function(column3) 
                        FROM Table [db_name.]table_name;
  ```

#### Create table by infer schema from a set of tables in star schema

 Register a temp table by joining all tables in star schema, then create carbon table using this temp table.

  ```ruby
  CREATE TEMP TABLE temp_tablename AS select_join_statement;
  CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
               [COMMENT table_comment]
         STORED BY ‘org.carbondata.hive.CarbonHanlder’
               [LIKE temp_tablename]
  ```
***

# SHOW TABLE
### Function
This command can be used to list all the tables in current schema or all the tables of a specific database.

### Syntax

  ```ruby
  SHOW TABLES [IN db_Name];
  ```

**Example:**

  ```ruby
  SHOW TABLES IN ProductSchema;
  ```

### Parameter Description
| Parameter | Description |
|-----------|-------------|
| IN db_Name | Name of the database. Required only if tables of this specific database are to be listed. |

### Usage Guideline
IN db_Name is optional.

### Scenarios
NA

***

# DROP TABLE
### Function
This command can be used to delete the existing table.

### Syntax

  ```ruby
  DROP TABLE [IF EXISTS] [db_name.]table_name;
  ```

**Example:**

  ```ruby
  DROP TABLE IF EXISTS productSchema.productSalesTable;
  ```

### Parameter Description
| Parameter | Description |
|-----------|-------------|
| db_Name | Name of the database. If not specified, current database will be selected. |
| table_name | Name of the table to be deleted. |

### Usage Guideline
In this command IF EXISTS and db_name are optional.

### Scenarios
NA

***
