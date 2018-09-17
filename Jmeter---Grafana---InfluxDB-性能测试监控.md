#### 一、InfluxDB的安装配置
 > 1. 下载InfluxDB
 > 2. windows版本解压后修改influxdb.conf
 > 3. 已修改过的config文件打开influxdb **`influxd -config influxdb.conf`**
 > 4. 运行influx.exe,打开influx的命令行界面

安装配置参考文章：[性能工具之JMeter+InfluxDB+Grafana打造压测可视化实时监控](https://mp.weixin.qq.com/s/nUNAz3Gma9fwoFNFA9Orog)

#### 二、Grafana的安装配置

Grafana是一个开源软件，拥有丰富的指标仪表盘和图形编辑器，适用Graphite, Elasticsearch, OpenTSDB, Prometheus，InfluxDB。简单点说就是一套开源WEB可视化平台。

 > 1. 官网(地址：`https://grafana.com/`)下载，解压即可
 > 2. 进入conf目录，新建custom.ini，并复制sample.ini到custom.ini。你应该编辑custom.ini，不要用defaults.ini。
默认的Grafana端口是3000，此端口需要Windows上的额外权限。编辑custom.ini和去掉http_port配置选项的注释（;是ini文件中的注释字符）并将其更改为8080或类似的内容。该端口不需要额外的Windows权限。
 > 3. 通过执行位于bin目录中grafana-server.exe的程序启动Grafana
 > 4. 通过`http://IP:8080/login`访问主页，用户名密码默认是admin/admin

**Jmeter在Grafana上展示压测数据有三种不同的配置方式：**

1、使用Jmeter的GraphiteBackendListenerClient监听，graphite方式需要更改influxdb.conf中与graphite相关的配置文件。具体操作参考[如何使用Grafana显示Jmeter数据（一）](https://www.blazemeter.com/blog/how-to-use-grafana-to-monitor-jmeter-non-gui-results?utm_source=blog&utm_medium=BM_blog&utm_campaign=how-to-use-grafana-to-monitor-jmeter-non-gui-results2)

2、使用Jmeter的org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient监听

3、使用现成的模板，Jmeter的rocks.nt.apm.jmeter.JMeterInfluxDBBackendListenerClient监听

后面两种要求Jmeter的版本在3.2及以上，具体步骤参考[如何使用Grafana显示Jmeter数据（二）](https://www.blazemeter.com/blog/how-to-use-grafana-to-monitor-jmeter-non-gui-results-part-2)

#### 三、InfluxDB的使用介绍



#### 其他参考文章：

[Jmeter + Grafana + InfluxDB 性能测试监控](https://www.cnblogs.com/yyhh/p/5990228.html)



