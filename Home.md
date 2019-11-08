针对flume的监控措施:
1 采用ganglia进行监控，已出使用文档。
2 采用grafana+flume+influxdb+telegraf的方式进行监控，目前需求框架已安装，自己测试了监控硬件的监测。
  针对flume相关数据的监控，思想是flume用http的方式输入json数据到网页，telegraf收集数据(input插件为httpjson，output插件为influxdb数 
  据库，grafana到influxdb数据库中采集数据并展示在web端),但是还没搞定。