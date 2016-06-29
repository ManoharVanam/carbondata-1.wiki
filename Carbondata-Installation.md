### Building CarbonData
Prerequisites for building CarbonData:
* Unix-like environment (Linux, Mac OS X)
* git
* Apache Maven (we recommend version 3.0.4)
* Java 7 or 8
* Scala 2.10
* Apache Thrift 0.9.3

I. Clone and build CarbonData
```
$ git clone https://github.com/HuaweiBigData/carbondata.git
```
II. Go to the root of the source tree
```
$ cd carbondata
```
III. Build the project 
* Build without test:
```
$ mvn -DskipTests clean package 
```
* Build along with test:
```
$ mvn clean package
```
* Build along with integration test cases: (Note : It takes more time to build)
```
$ mvn -Pintegration-test clean package
```
* Build with different spark versions (Default it takes Spark 1.5.2 version)
```
$ mvn -Pspark-1.5.2 clean package
```
or 
```
$ mvn -Pspark-1.6.1 clean install
```
