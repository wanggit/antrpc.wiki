多个服务之间进行相互调用时，调用日志可以记录接口的使用频率与响应时间以及整个调用链路。AntRpc也提供了调用链路日志，默认未开启。可以通过以下配置开启日志记录，并把日志发送到Kafka中，再由[日志接收器](https://github.com/wanggit/antrpc_log_analyzer)接收Kafka的消息，最后把日志存储到Elasticsearch中，交由Kibana进行分析。
```properties
antrpc.call-log-reporter-config.enable-report=true
antrpc.call-log-reporter-config.report-argument-values=true
antrpc.call-log-reporter-config.kafka-topic=antrpc_call_log
antrpc.call-log-reporter-config.type=io.github.wanggit.antrpc.client.monitor.report.KafkaLogReporter

spring.kafka.producer.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
```
`antrpc.call-log-reporter-config.enable-report`设置为`true`表示开启日志记录; 

`antrpc.call-log-reporter-config.report-argument-values`设置为`true`表示请求参数是否包含在日志中; 

`antrpc.call-log-reporter-config.kafka-topic`设置Kafka的消息topic; 

`antrpc.call-log-reporter-config.type`设置为`io.github.wanggit.antrpc.client.monitor.report.KafkaLogReporter`表示使用`Kafka`日志上报器；

