Welcome to the Kafka-producer-consumer-config-windows wiki!

These are the steps I followed to run kafka on Windows
1. Install Zookeeper first (I [Download](http://www-eu.apache.org/dist/zookeeper/stable/)v3.4.12) zookeeper-3.4.12.tar.gz
2. Open zookeeper-3.4.12/conf and rename the zoo_sample.cfg to zoo.cfg and also change the path for dataDir path in the zoo.cfg
2. Extract Zookeeper and run this command in powershell/cmd \zookeeper-3.3.6\bin>.\zkServer.cmd Now this should up a Zookeeper instance on localhost:2181
3. Download Kafka binary version (I [Download](https://www.apache.org/dyn/closer.cgi?path=/kafka/2.0.0/kafka_2.12-2.0.0.tgz)v2.12.2.0)kafka_2.12.2.0.tgz
4. Extract Kafka, time to modify some configs and Inside Kafka extraction you can find .\config\server.properties
5. In .\config\server.properties replace log.dirs=c:/kafka/kafka-logs
6. Now Kafka supporting with windows .bat scripts, You can find these files inside ./bin/windows folder
7. Start new tab cmd window and run this command to start Kafka broker  .\bin\windows\kafka-server-start.bat .\config\server.properties
8. DONE!, Now you have a running Zookeeper instance and a Kafka broker.
9. Open a new command prompt and create a topic with name test-topic, that has only one partition & one replica.
     C:\kafka_2.12-2.0>.\bin\windows\kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test-topic
10. Next Open a new command prompt and create a producer to send message to the above created test-topic and send a message - Hello World to it-
     C:\kafka_2.12-2.0>.\bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic test-topic
11. Finally Open a new command prompt and start the consumer which listens to the topic test-topic we just created above. We will get the message we had sent using the producer
   C:\kafka_2.12.2.0>.\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic test-topic --from-beginning
12. Just testing purpose, we can open both cmd windows in side by side and start test message via Producer and listen message in consumer END