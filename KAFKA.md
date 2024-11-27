KAFKA : 

Learning : 

Linkedin -> first go throw some simple pics and diagrams to understand the lite
* https://javatechonline.com/how-to-work-with-apache-kafka-in-spring-boot/
Javatpoint -> complete theory 
* https://www.baeldung.com/apache-kafka 
* https://www.baeldung.com/spring-kafka
* https://developer.confluent.io/get-started/spring-boot/#prerequisites
* https://medium.com/@abhishekranjandev/a-comprehensive-guide-to-integrating-kafka-in-a-spring-boot-application-a4b912aee62e
* https://hilla.dev/blog/full-stack-reactive-kafka-spring-boot-application-tutorial/

Kafka Practice for producer , Consumer 
Kafka Interview qns and programs 
if time permits youtube videos and pulsescure


---------------------------------------------

Apache Kafka is a distributed data streaming platform that can publish, subscribe to, store, and process streams of records in real time.



Producer : 
--------------------------------------

Producer is used to push the messages/data to the topic 

Kafka message contains topic, key , timestamp , value , partition (optional)

When producer pushes the msg, it will send to kafka cluster from there it will be distributed to brokers. 

If the kafka msg has a key , it will follow the hashing technique to find the right partition then it will push the message into respective brokers which has that partition. 
		
		Here, if we want to maintain the order of messages in the partition while consume then we should pass the key in the kafka mesasge. because if we pass key as '1234' and 100 messages then for this key it will push the messages into the same partition in sequence order and while consume , it will be read in the same order. 

If the kafka msg does not have a key, then it follow round robin technique and it will push the messages to the one by one partition with respective brokers.
		Here, we are not gaurantee that while consume we will read the messages from the partition for a particular order for a one group. Since key is null, all the messages distributed across multiple partitions and while consume it can be read in one by one partition but it scattered across the board.
		
		
while pushing the messsage we can mention that which partition to go from producer but it will be performance issue. 



Consumer : 
--------------------------------------------

Each consumer should have one consumer group and that group should have access to read a topic.

Consumer should mention a topic name to read a message . Consumer will go to the cluster and it will assign the broker and under that assign one partition to read the messages in the sequence order.

One consumer can read only one partition from a broker and broker will track a last read offset number for a consumer group . 

EX : Consumer group -> FAFR 

	3 instances are running for consumer .
	
	have 3 partition in 3 broker 
	
	Broker 1                         Broker 2                       Broker 3 

	partition-0                      partition-1                    partition-2 
    1,2,3,4,5,6                      1,2,3,4                        1,2,3
	
	
	
Broker will track the details like 

FAFR : partition-0 -> read-offset - 3 ,partition-1 -> read-offset - 2 , partition-2 -> read-offset - 1

so that whenever application stops and restart , it will resume from where it left.


If one consumer instance is failing it will regroup the remaining instances and read from partitions.

Consumer will read a message from partition as same order it inserted the messages . 



Consumer Group : 
-------------------------------------------------

Topic can be interacted by only Consumer group and it has the consumer. It should have a access to read a topic.

one Consumer group can have access to read multiple topics.



Topic : 

Topic is a channel where producer can push the messages. 

you can consider as a table in database or folder in a file system. 

Topic should have a name.

Topic can be given access to multiple consumer groups to read and push.

Topic is splitted with partition. you can consider as a sub folders in a file or spilt files in a folder.

Partitions : 

Partitions are a splitted sections of topics , each partition can insert a message with sequential order. 

It cannot be changed and deleted , its immutable. 

In a partition, message can be added at last with a offset number (number of messages + 1). 

Each message will be ordered by offset within partitions only. 

Same offset number can be present in different partition by  message will not be same.

One partition can sit in only one broker. 

EX : Topic - kafkamessage , has 3 partition and pushsed 10 messages . based on key it will decide the partition , has 3 Brokers


Broker 1 : Partition-0
--------------------
offset -> 0   (message-1) ,         1 (message-2)     ,          2  (message-3)    , 3  (message-4)


Broker 2 : Partition-1
--------------------
offset -> 0   (message-5) ,         1 (message-6)     ,          2  (message-7)    


Broker 3 : Partition-2
--------------------
offset -> 0   (message-8) ,         1 (message-9)     ,          2  (message-10)   



Broker : 
----------------------------------------------


Brokers are Kafka servers, which sits inside the cluster. Kafka cluster has minimum 3 brokers. 

Each broker will have a topic - paritions and same topic -paritions will not be available in other brokers.

Broker can have multiple topics and its paritions. it will be registered with zookeeper for logs and maintain.

In a broker it has replica has well , if replica factor is 3 then it will create 3*number of paritions in a broker which will take a copy of each paritions in across broker. So if one broker fails it will take the data from other broker ,replica. 

Cluster : 
-------------------------------------------------

Multiple brokers are combined together and its called as cluster.


Offset : 
------------------------------------------

Offset is unique number added over a paritions in a sequence manner which is not changable. Also whenever consumer consumes this offset it will be tracked in a broker.

Zookeeper :
---------------------------------------- 


Zookeeper is responsible for register the brokers and maintain the logs , nodes and keep the paritions count. 



Kraft : 
---------------------------------------

In latest kafka , zookeeper is removed and this technique has been implemented which uses same technique internally.


In kafka messages uses file system in-memory data , and at max 7 days all the messages will be there then it will be deleted. We can configure this .



Replica:
-------------------------------------

Another important feature of kafka is replication.

When we create a topic itself we should mention that paritions and replica factor (it should be greater than > 1)

So when we create a replication factor and paritions (replication factor * paritions ) -> EX -> i have 3 brokers , 9 paritions , 3 replica factor = in total 27 paritions will be created.

out of 27 paritions (9 paritions are leader) , remaining all considerd as ISR. 

Broker 1                     Broker 2                      Broker 3 

Partition-0 (Leader)       Partition-1 (Leader)           Partition-2 (Leader)
Partition-3 (Leader)       Partition-4 (Leader)           Partition-5 (Leader)
Partition-6 (Leader)       Partition-7 (Leader)           Partition-8 (Leader)
Partition-1 (ISR)          Partition-0 (ISR)              Partition-0 (ISR)
Partition-2 (ISR)          Partition-3 (ISR)              Partition-3 (ISR)
Partition-4 (ISR)          Partition-6 (ISR)              Partition-6 (ISR)
Partition-5 (ISR)          Partition-2 (ISR)              Partition-1 (ISR)
Partition-7 (ISR)          Partition-5 (ISR)              Partition-4 (ISR)
Partition-8 (ISR)          Partition-8 (ISR)              Partition-7 (ISR)


ISR(in-sync-replica).


So whenever consumer/producer uses a any Broker paritions it will go to leader paritions only. ISR is a backup purpose. 

If any broker fails then , in that broker leader paritions definitely will have back up in some other broker, so that broker ISR paritions will act as a leader . if Broker backs to normal then it will act as usual. 


That's y Kafka is fault tolerance. 

this replication factor and partition distribution managed in zoo keeper. In a broker if one partition is leader same partition will not be ISR in same broker. other than leader partitions , remaining all ISR paritions from other brokers only 
-----------------------------------






https://javatechonline.com/how-to-work-with-apache-kafka-in-spring-boot/



Zero-Copy Kafka bypasses the application layer altogether and sends data directly from the file system cache to the socket buffer, drastically reducing CPU usage and minimizing data copying, hence, the name 'zero-copy'.

https://www.linkedin.com/feed/update/urn:li:activity:7162687241209790464/?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7162687241209790464%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29



The followers(brokers) will be allowed to synchronize the data. But, in the presence of a leader, none of the followers is allowed to serve the client's request. These replicas are known as ISR(in-sync-replica). So, Apache Kafka offers multiple ISR(in-sync-replica) for the data.

Why kafka is fast ? 

Kafka's speed is a result of its distributed architecture, effective partitioning, optimizations for both write and read operations, zero-copy technology, and the strategic use of batching and compression.


Practice : 

javatpoint
linked in 
all other producer and consumer 



----------------

Add below dependency to produce/consume a message : 

<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>


To Produce : 

we need to autowire the kafkatemplate to produce the messages : 
 @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;
	
	
	
To Consume : 

Add kafkaListener to read the msgs 
@KafkaListener(topics = "${myapp.kafka.topic}",groupId = "xyz")


Another option to read the message from message queue is Spring-cloud-stream. Which has more functionalities than kafka listener . Benefits over kafka listener added below link. If you want to read the message from Kafka better you can use Spring-cloud-stream instead of kafka listener. 
And it act as a middle layer b/w kafka consumer and topic. It will bind the object and then can sent the messages to another topic.
Also if producer send messages as Object , then we no need to deserialize the object to consume and bind the object.

If we use KafkaListener then we should add additional deserializor class to bind the object to consume the kafka responses.

So Cloud stream is prefered to receive the kafka messages. Also cloud stream can send the messages as producers.

For kafka listener and Cloud listener can read the message headers in same fashion. We can read the key also if producer push the message with key.

If you are using the kafka template to push the messages either String or custom objects then you should put the property for serialize that message value.


To push the kafka messages you can use the Kafka template , so already derived methods are there . But only for consume then we can use the clos

<dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-stream</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-stream-binder-kafka</artifactId>
        </dependency>


https://stackoverflow.com/questions/47312542/spring-kafka-vs-spring-cloud-stream-kafka


@EnableBinding -> @EnableBinding configures the application to bind the channels INPUT and OUTPUT defined within the interface Processor. Both channels are bindings that can be configured to use a concrete messaging-middleware or binder.



metadata about the message is available from message headers. You can use the following header names to retrieve the headers of the message:

KafkaHeaders.RECEIVED_MESSAGE_KEY (now .RECEIVED_KEY)

KafkaHeaders.RECEIVED_TOPIC

KafkaHeaders.RECEIVED_PARTITION_ID (now .RECEIVED_PARTITION)

KafkaHeaders.RECEIVED_TIMESTAMP

KafkaHeaders.TIMESTAMP_TYPE

@Header(KafkaHeaders.OFFSET)

--------------------

Whenever we consume a message by consumer group it will check in zookeeper whether this group entry already exists or not , if exists it will pull the details of each paritions and their offset then it will start read from that offset. 
if consumer group entry not exists then it will create a entry and it will reset the offset count for those partitions with latest offset number And it will read from there. So it will start receiving the new messages from consumer group registered to zookeeper.

If existing consumer group goes down and comes back , same entry will present in zookeeper then it will receive missing messages and new messages from offset.

If already messages started pushing to the topic and few consumer groups consuming and new consumer group started pulling , it will not pull the old data since the group name entry not found in zookeeper. It will get the latest messages but next time if goes down and up that time it will pick up the missing messages. 