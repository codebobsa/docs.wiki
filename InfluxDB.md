### InfluxDB 다운로드
`wget https://dl.influxdata.com/influxdb/release/influxdb-1.7.7.x86_64.rpm`

### InfluxDB 설치
`sudo yum localinstall influxdb-1.7.7.x86_64.rpm`

### InfluxDB 실행
`sudo systemctl start influxdb`

### 실행확인
`systemctl status influxdb`

### InfluxDB CLI
`// 실행`
`$ influx`
`Connected to http://localhost:8086 version 1.7.7`
`InfluxDB shell version: 1.7.7`
`// 종료`
`> exit`