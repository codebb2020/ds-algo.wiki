

kafka-topics.bat -- run from anywhere

First start the zookeeper and then the kafka.
Zookeeper:

dataDir=C:/bb/programming/kafka/data/zookeeper


==the port at which the clients will connect
clientPort=2181

To start zookeeper, go to kafka directory and run: zookeeper-server-start.bat config/zookeeper.properties

To verify that it has started fine, check for this log:
[2021-01-06 13:54:43,469] INFO binding to port 0.0.0.0/0.0.0.0:2181 (org.apache.zookeeper.server.NIOServerCnxnFactory)


To start the kafka, go to kafka directory, and run: kafka-server-start.bat config/server.properties

To verify that it has started fine, check this log:
[2021-01-06 13:59:21,740] INFO [KafkaServer id=0] started (kafka.server.KafkaServer)


**From CLI**

kafka-topics --zookeeper 127.0.0.1:2181 --list

kafka-topics --zookeeper 127.0.0.1:2181 --topic <topic_name> --create --partitions <number> --replication-factor <number_of_brokers>

kafka-topics --zookeeper 127.0.0.1:2181 --topic <topic_name> --describe

kafka-topics --zookeeper 127.0.0.1:2181 --topic <topic_name> --delete

**Producer from CLI**

kafka-console-producer --broker-list 127.0.0.1:9092 --topic <topic_name>

** Consumer from CLI **

kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic <topic_name>  ----You will only read messages for the time this consumer started

To read all messages from the beginning,
kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic <topic_name> --from-beginning



