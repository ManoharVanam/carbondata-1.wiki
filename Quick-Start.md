### 1 Install Carbondata

download a packaged release of  [Spark 1.5.0 or later](http://spark.apache.org/downloads.html)

configure the Hive Metastore using Mysql (you can use this key words to search: mysql hive metastore) and  move mysql-connector-java jar to ${SPARK_HOME}/lib

download [thrift](https://thrift.apache.org/) ， rename to thrift and add to path

download [carbondata code](https://github.com/HuaweiBigData/carbondata)   and build carbondata
```PowerShell
cd carbondata
mvn clean install -DskipTests

cp assembly/target/scala-2.10/carbondata_*.jar ${SPARK_HOME}/lib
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
create CarbonContext instance
```Scala
import org.apache.spark.sql.CarbonContext
import java.io.File
import org.apache.hadoop.hive.conf.HiveConf
val cc = new CarbonContext(sc, "./carbondata/store")
cc.setConf("carbon.kettle.home","./carbondata/carbonplugins")
val metadata = new File("").getCanonicalPath + "/carbondata/metadata"
cc.setConf("hive.metastore.warehouse.dir", metadata)
cc.setConf(HiveConf.ConfVars.HIVECHECKFILEFORMAT.varname, "false")
```

create table

```
cc.sql("create table if not exists table1 (id string, name string, city string, age Int) STORED BY 'org.apache.carbondata.format'")
```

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

load data to table1 in spark shell

```Scala
val dataFilePath = new File("").getCanonicalPath + "/carbondata/sample.csv"
cc.sql(s"load data inpath '$dataFilePath' into table table1")
```

query data from table1
```Scala
cc.sql("select * from table1").show
cc.sql("select city, avg(age), sum(age) from table1 group by city").show
```