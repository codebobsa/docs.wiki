### InfluxDB 다운로드
`wget https://dl.influxdata.com/influxdb/release/influxdb-1.7.7.x86_64.rpm`

### InfluxDB 설치
`sudo yum localinstall influxdb-1.7.7.x86_64.rpm`

### InfluxDB 실행
```bash
# 실행
sudo systemctl start influxdb

# 확인
systemctl status influxdb
```

### InfluxDB CLI
influx를 입력한다
```bash
$ influx
Connected to http://localhost:8086 version 1.7.7
InfluxDB shell version: 1.7.7
>
```
### DB 및 measurement
show databases (데이터베이스 조회)
```
> show databases
name: databases
name
----
_internal
```
use dbname (데이터베이스 선택)
```
> use _internal
Using database _internal
```
show measurements (measurement 조회)
```
> show measurements
name: measurements
name
----
cq
database
httpd
queryExecutor
runtime
shard
subscriber
tsm1_cache
tsm1_engine
tsm1_filestore
tsm1_wal
write
```
