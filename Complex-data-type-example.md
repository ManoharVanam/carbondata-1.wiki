**Create table with complex types example sql**
```sql
create table complexTypeTable (
  deviceInformationId int,
  channelsId string,
  ROMSize string,
  purchasedate string,
  mobile struct<imei:string,
                imsi:string>,
  MAC array<string>,
  locationinfo array<struct<ActiveAreaId:int,
                            ActiveCountry:string,
                            ActiveProvince:string,
                            Activecity:string,
                            ActiveDistrict:string,
                            ActiveStreet:string>>,
  proddate struct<productionDate: string,
                  activeDeactivedate: array<string>>,
  gamePointId double,
  contractNumber double)
row format delimited fields terminated by ','
collection items terminated by '$$' map keys terminated by ':'
```

**Sample input complexdata.csv rows:**
```text
deviceInformationId,channelsId,ROMSize,purchasedate,mobile,MAC,locationinfo,proddate,gamePointId,contractNumber
1,109,4ROM size,29-11-2015,1AA1$2BB1,MAC1$MAC2$MAC3,7:Chinese:Hubei Province:yichang:yichang:yichang$7:India:New Delhi:delhi:delhi:delhi,29-11-2015$29-11-2015:29-11-2015,109,2738.562
10,93,1ROM size,29-11-2015,1AA10$2BB10,MAC4$MAC5$MAC6,7:Chinese:Hubei Province:yichang:yichang:yichang$7:India:New Delhi:delhi:delhi:delhi,30-11-2015$30-11-2015:30-11-2015,93,1714.635
100,2591,2ROM size,29-11-2015,1AA100$2BB100,MAC7$MAC8$MAC9,4:Chinese:Hunan Province:xiangtan:xiangtan:jianshelu$4:India:Hunan Province:xiangtan:xiangtan:jianshelu,01-12-2015$01-12-2015:01-12-2015,2591,1271
1000,2531,2ROM size,29-11-2015,1AA1000$2BB1000,MAC10$$MAC12,6:Chinese:Hubei Province:wuhan:hongshan:hongshan$6:India:New Delhi:wuhan:hongshan:hongshan,02-12-2015$02-12-2015:02-12-2015,2531,692
```

**Load data into cube with complex types**
```sql
load data local inpath 'complexdata.csv' into table complexTypeTable
```

**Query data**
```sql
// filter on complex ARRAY type with index filter
select mobile, proddate.activeDeactivedate, MAC[0] from complexTypeTable  where MAC[0] like 'MAC1%'

// filter on complex STRUCT type
select mobile, proddate.activeDeactivedate  from complexTypeTable where mobile.imei = '1AA1' or mobile.imsi = ''

// filter on complex STRUCT<ARRAY>
select mobile, proddate.activeDeactivedate[0] from complexTypeTable where proddate.activeDeactivedate[0] = '29-11-2015'

// filter on complex ARRAY<STRUCT>
select mobile, locationinfo[0] from complexTypeTable where locationinfo[0].ActiveCountry = 'Chinese'

// complex type aggregation and group by complex type
select mobile, count(proddate) from complexTypeTable group by mobile
```