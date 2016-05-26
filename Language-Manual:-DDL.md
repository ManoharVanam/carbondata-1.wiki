In carbon-spark integration project, user can create table using SparkSQL by following DDL

### Create table by specifying schema
For create table, Carbon Use Hive DDL as is. It is completely compatible with Hive DDL and no deviation. Carbon's extra configurations are given as table properties.
```
CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
  [(col_name data_type [COMMENT col_comment], ...)]
  [COMMENT table_comment]
	[PARTITIONED BY (col_name data_type [COMMENT col_comment], ...)]
  STORED BY ‘org.carbondata.hive.CarbonHanlder’
  [TBLPROPERTIES (property_name=property_value, ...)]    
  [AS select_statement]; // Copy Data from another SPARK SQL/Hive Table
```
TBLPROPERTIES:
* Dictionary Encoding Configuration

By Default dictionary encoding will be enabled for all String columns, and disabled for non-string columns. User can include and exclude columns for dictionary encoding, by default all string columns are encoded using dictionary.
```
TBLPROPERTIES ('DICTIONARY_EXCLUDE'='column1, column2') 
TBLPROPERTIES ('DICTIONARY_INCLUDE'='column1, column2') 
```

* Row/Column Format Configuration

Column groups with more than one column are stored in row format instead of columnar format. By default each column is a separate column group
```
TBLPROPERTIES ("COLUMN_GROUPS"="(column1,column3),(Column4,Column5,Column6)") 
```

* MDK Index Order

Only columns specified in this table properties will participate in MDK index and global sort, in the order specified.
```
TBLPROPERTIES ("MDK_INDEX_ORDER"="column1, column2") 
```

### Create table by infer schema from a given table
```
CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
  [COMMENT table_comment]
  STORED BY ‘org.carbondata.hive.CarbonHandler’
  [LIKE another_table_name]
```
[LIKE another_table_name] means it will create the table using the schema of another_table. For example, user can create a table t1 from a CSV file, and use t1 in LIKE clause to create carbon table, then carbon table will infer the schema using this CSV file.
```
CREATE AGGREGATETABLE column1, column2, function(column3) FROM Table [db_name.]table_name;
```

### Create table by infer schema from a set of tables in star schema
Firstly, register a temp table by joining all tables in star schema, then create carbon table using this temp table
```
CREATE TEMP TABLE temp_tablename AS select_join_statement;
CREATE TABLE [IF NOT EXISTS] [db_name.]table_name 
  [COMMENT table_comment]
  STORED BY ‘org.carbondata.hive.CarbonHanlder’
  [LIKE temp_tablename]
```