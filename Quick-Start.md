### 1 Install Carbondata

download a packaged release of  [Spark 1.5.0 or later](http://spark.apache.org/downloads.html)

configure the Hive Metastore using Mysql (you can use this key words to search: mysql hive metastore) and  move mysql-connector-java jar to ${SPARK_HOME}/lib

download [carbondata code](https://github.com/HuaweiBigData/carbondata)   and build carbondata
```PowerShell
cd carbondata
mvn clean install -DskipTests

cp assembly/target/scala-2.10/carbondata*shade.jar ${SPARK_HOME}/lib
mkdir ${SPARK_HOME}/carbondata
cp -r processing/carbonplugins ${SPARK_HOME}/carbondata
```

### 2 Interactive Data Analysis
run spark shell
```PowerShell
cd ${SPARK_HOME}
carbondata_jar=./lib/$(ls -1 lib |grep "^carbondata_.*\.jar$")
mysql_jar=./lib/$(ls -1 lib |grep "^mysql.*\.jar$")
./bin/spark-shell --master local --jars ${carbondata_jar},${mysql_jar}
```
create OlapContext instance
```Scala
import org.apache.spark.sql.CarbonContext
import java.io.File
val cc = new CarbonContext(sc, "./carbondata/store")
cc.setConf("carbon.kettle.home","./carbondata/carbonplugins")
val metadata = new File("").getCanonicalPath + "/carbondata/metadata"
cc.setConf("hive.metastore.warehouse.dir", metadata)
```

create cube “cube1”

`
cc.sql("CREATE CUBE cube1 DIMENSIONS (id STRING, name STRING, city STRING) MEASURES (age INTEGER) OPTIONS(PARTITIONER[CLASS='org.carbondata.integration.spark.partition.api.impl.SampleDataPartitionerImpl',COLUMNS=(id),PARTITION_COUNT=1])").show
`

create sample.csv file in ${SPARK_HOME}/carbondata directory.

```PowerShell
cd ${SPARK_HOME}/carbondata
cat > sample.csv << EOF
id,name,city,age
1,david,shenzhen,31
2,eason,shenzhen,27
3,jarry,wuhan,35
EOF
```

load data to cube in spark shell

`
cc.sql("load data fact from './carbondata/sample.csv' into cube cube1 options(delimiter ',', fileheader 'id,name,city,age')").show
`

query data from cube
```Scala
cc.sql("select * from cube1").show
cc.sql("select city, avg(age), sum(age) from cube1 group by city").show
```