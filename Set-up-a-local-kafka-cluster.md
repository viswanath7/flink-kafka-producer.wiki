To have a basic understanding of kafka, kindly refer to my slides in [slideshare](http://www.slideshare.net/viswanath7/apache-kafka-57130330). That should provide you the necessary background information.

## Kafka installation

Download kafka from its official website. 
The latest version of kafka was 0.9.0.0 at the time of writing so I've extracted [kafka_2.11-0.9.0.0.tgz](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.9.0.0/kafka_2.11-0.9.0.0.tgz) to install kafka locally on my machine under ~/tools/. Kafka comes with a bundled zookeeper so that's taken care for us.

## Cluster, broker and producer set-up
* Start bundled zookeeper server by pointing to its configuration file.

```
cd tools/kafka_2.11-0.9.0.0/

./bin/zookeeper-server-start.sh config/zookeeper.properties```

* Start default kafka broker. Broker would connect to zookeeper and that'd be evident in log file entries

`cd tools/kafka_2.11-0.9.0.0/`
`./bin/kafka-server-start.sh config/server.properties`

* Create a topic named _**demo**_ with 1 partition and replication factor 1

`cd tools/kafka_2.11-0.9.0.0/`
`./bin/kafka-topics.sh --create --topic demo --zookeeper localhost:2181 --partitions 1 --replication-factor 1`

***

Start a bundled console consumer and producer to verify the correctness of your set-up. 

***


* Consume from the topic using console consumer

`./bin/kafka-console-consumer.sh --topic demo --zookeeper localhost:2181`

* Populate the topic using console producer (Write something and hit ENTER)

`cd tools/kafka_2.11-0.9.0.0/`
`./bin/kafka-console-producer.sh --topic demo --broker-list localhost:9092`

***

Hello world

This is kafka

and it works

Now, isn't that absolutely fantastic?

***
