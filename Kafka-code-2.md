
package com.spring.kafka.KafkaTestConsumer2.consumer;


import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.spring.kafka.KafkaTestConsumer2.model.KafkarMessageList;
import com.spring.kafka.KafkaTestConsumer2.repository.MessageRepository;
import lombok.extern.slf4j.Slf4j;
import org.apache.kafka.clients.consumer.Consumer;
import org.apache.tomcat.util.codec.binary.Base64;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.stream.annotation.EnableBinding;
import org.springframework.cloud.stream.annotation.StreamListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.messaging.handler.annotation.Headers;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.util.Map;

@EnableBinding({ KafkaMessageConsumer.class })
@Slf4j
@Component
public class CloudConsumer {

    @Autowired
    MessageRepository messageRepository;


    @StreamListener(KafkaMessageConsumer.FAN_EVENT_CHANNEL)
    public void consume(KafkarMessageList kafkarMessageList,
                        @Header(KafkaHeaders.RECEIVED_PARTITION_ID) int partition,
                        @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
                        @Header(KafkaHeaders.OFFSET) String offset,
                        @Header(name = KafkaHeaders.RECEIVED_MESSAGE_KEY, required = false) byte[] key1,
                        @Header(KafkaHeaders.CONSUMER) Consumer<?, ?> consumer,
                        @Headers Map<String, Object> headers) {
        log.info("Message received by Cloud consumer xyz : message {} and offset {} --->  " , kafkarMessageList.toString(),offset);
        if(key1 != null) {
            String a=  new String(key1);
            log.info("key1  --> " + key1);
            log.info("a  --> " + a);
        }
        try {
            log.info("Object ---> " + new ObjectMapper().writeValueAsString(kafkarMessageList));
        } catch (JsonProcessingException e) {
            throw new RuntimeException(e);
        }
        messageRepository.setKafkamessageList(kafkarMessageList.getKafkaResponseList());
        headers.forEach((key, value) -> System.out.println(key + ": " + value));

    }
    }



------------------

/*
package com.spring.kafka.KafkaTestConsumer2.consumer;

import com.spring.kafka.KafkaTestConsumer2.repository.MessageRepository;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class Consumer {

 */
/*   @Autowired
    MessageRepository messageRepository;

    @KafkaListener(topics = "${myapp.kafka.topic}",groupId = "abc")
    public  void consume(String message, @Header(KafkaHeaders.OFFSET) String offset){
        log.info("Message received by consumer abc : message {} and offset {} --->  " , message,offset);
        messageRepository.setMessage(message);
    }
*//*



}
*/

--------------------------

package com.spring.kafka.KafkaTestConsumer2.consumer;

import org.springframework.cloud.stream.annotation.Output;
import org.springframework.messaging.MessageChannel;
import org.springframework.messaging.SubscribableChannel;


import org.springframework.cloud.stream.annotation.Input;

public interface KafkaMessageConsumer {
  String FAN_EVENT_CHANNEL = "fanEvent";

  @Input(FAN_EVENT_CHANNEL)
  SubscribableChannel orderHdrMessage();

 /* @Output(FAN_EVENT_CHANNEL)
  MessageChannel sendMessage();*/
}


------------------------


package com.spring.kafka.KafkaTestConsumer2.controller;

/*//import com.spring.kafka.KafkaTestConsumer2.consumer.Consumer;
import com.spring.kafka.KafkaTestConsumer2.model.KafkaResponse;
//import com.spring.kafka.KafkaTestConsumer2.producer.Producer;
import com.spring.kafka.KafkaTestConsumer2.producer.Producer;
import com.spring.kafka.KafkaTestConsumer2.repository.MessageRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;*/
import com.spring.kafka.KafkaTestConsumer2.service.ServiceTest;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.stream.Collectors;

@RestController
public class KafkaRestController {


  /*  @Autowired
    Producer producer;
*/
    @Autowired
    ServiceTest serviceTest;

    @GetMapping("/getAll")
    public String getAllMessages() {
        //System.out.println("messageRepository controller " + messageRepository.hashCode());
        for (int i=0;i<10;i++){
            serviceTest.asyncWithoutReturn() ;
        }

        return  "Success";
    }



    @GetMapping("/getAllReturn")
    public String getAllMessagesReturn() {
        List<CompletableFuture<String>> completableFutureList = new ArrayList<>();
        //System.out.println("messageRepository controller " + messageRepository.hashCode());
        for (int i=0;i<10;i++){
            completableFutureList.add(serviceTest.performAsyncTask() );
        }
        List<String> list2=completableFutureList.stream().map(obj1 -> obj1.join()).collect(Collectors.toList());


        return  list2.toString();
    }
}


/*   @Autowired
    Consumer consumer;*//*


    @Autowired
    MessageRepository messageRepository;

    @GetMapping("/send")
    public String sendMsg(
            @RequestParam("msg") String message) {
        producer.sendMessage(message);
        return "" +"'+message +'" + " sent successfully!";
    }

 */
/*   @GetMapping("/getAll")
    public String getAllMessages() {
        System.out.println("messageRepository controller " + messageRepository.hashCode());
        return messageRepository.getAllMessage() ;
    }*//*


    @GetMapping("/getAll")
    public List<KafkaResponse> getAllMessages() {
        System.out.println("messageRepository controller " + messageRepository.hashCode());
        return messageRepository.getKafkamessageList() ;
    }
}
*/

--------------------------

package com.spring.kafka.KafkaTestConsumer2.model;

import lombok.Data;

@Data
public class KafkaResponse {

    private String name;
    private int age;
    private String company;
    private int salary1;
    private String dummy;

}

----------------------

package com.spring.kafka.KafkaTestConsumer2.model;

import lombok.Data;
import org.springframework.messaging.Message;
import org.springframework.messaging.MessageHeaders;

import java.util.List;

@Data
public class KafkarMessageList  {

    private List<KafkaResponse> kafkaResponseList;
    private String status;
    private String data;

}

-------------------

package com.spring.kafka.KafkaTestConsumer2.model;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.json.JsonMapper;
import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Deserializer;

import java.io.IOException;

public class MessageDeSerializer implements Deserializer<KafkarMessageList> {

    public static final ObjectMapper mapper = JsonMapper.builder()
            .findAndAddModules()
            .build();

    @Override
    public KafkarMessageList deserialize(String topic, byte[] data) {
        try {
            return mapper.readValue(data, KafkarMessageList.class);
        } catch (IOException e) {
            throw new SerializationException(e);
        }
    }
}

---------------


package com.spring.kafka.KafkaTestConsumer2.model;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.json.JsonMapper;
import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Serializer;

public class MessageSerializer implements Serializer<KafkarMessageList> {

    public static final ObjectMapper mapper = JsonMapper.builder()
            .findAndAddModules()
            .build();

    @Override
    public byte[] serialize(String topic, KafkarMessageList message) {
        try {
            return mapper.writeValueAsBytes(message);
        } catch (JsonProcessingException e) {
            throw new SerializationException(e);
        }
    }
}

---------------------


/*
package com.spring.kafka.KafkaTestConsumer2.producer;


import com.spring.kafka.KafkaTestConsumer2.consumer.KafkaMessageConsumer;
import com.spring.kafka.KafkaTestConsumer2.model.KafkaResponse;
import com.spring.kafka.KafkaTestConsumer2.model.KafkarMessageList;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.stream.annotation.EnableBinding;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.messaging.Message;
import org.springframework.messaging.MessageChannel;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.messaging.support.MessageBuilder;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

@Component
@Slf4j
@EnableBinding({ KafkaMessageConsumer.class })
public class Producer {

   */
/* @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    @Value("${myapp.kafka.topic}")
    private String topic;*//*


    @Qualifier("fanEvent")
    @Autowired
    MessageChannel sendMessage;

    @SendTo(KafkaMessageConsumer.FAN_EVENT_CHANNEL)
    public void sendMessage(String message){
        log.info("Sending messages ----> {} " ,  message);
        log.info("Sending cloud  messages ----> {} " ,  message);
        KafkaResponse kafkaResponse=new KafkaResponse();
        kafkaResponse.setName("Sunil");
        kafkaResponse.setCompany("Bny");
        kafkaResponse.setAge(30);
        kafkaResponse.setSalary(300000);

        KafkaResponse kafkaResponse2=new KafkaResponse();
        kafkaResponse2.setName("Kumat");
        kafkaResponse2.setCompany("Wells fargo");
        kafkaResponse2.setAge(35);
        kafkaResponse2.setSalary(500000);

        List<KafkaResponse> kafkaResponseList = new ArrayList<>();
        kafkaResponseList.add(kafkaResponse);
        kafkaResponseList.add(kafkaResponse2);


        KafkarMessageList kafkarMessageList=new KafkarMessageList();
        kafkarMessageList.setKafkaResponseList(kafkaResponseList);
        kafkarMessageList.setStatus("Success");
        MessageBuilder.fromMessage(kafkarMessageList).build();
      //  sendMessage.send( kafkarMessageList);
       // kafkaTemplate.send(topic,message);
    }
}

*/


--------------------

package com.spring.kafka.KafkaTestConsumer2.repository;

import com.spring.kafka.KafkaTestConsumer2.model.KafkaResponse;
import lombok.Data;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

@Component
@Data
public class MessageRepository {

private List<String> messageList=new ArrayList<>();
  private   List<KafkaResponse> kafkaResponseList = new ArrayList<>();
    public void setMessage(String msg){
        messageList.add(msg);
    }

    public void setKafkamessageList(List<KafkaResponse> list){
        kafkaResponseList.addAll(list);
    }

    public List<KafkaResponse> getKafkamessageList(){
        return kafkaResponseList;
    }

    public String getAllMessage(){
        return messageList.toString();
    }

}

--------------

package com.spring.kafka.KafkaTestConsumer2.service;

import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import java.util.Date;
import java.util.concurrent.CompletableFuture;

@Service
public class ServiceTest {

    @Async
    public void asyncWithoutReturn(){
      sample();
    }

    @Async
    public CompletableFuture<String> performAsyncTask() {
        // Simulate a time-consuming task
        try {
            System.out.println(new Date() + " "+Thread.currentThread().getName()+" Started job");
            Thread.sleep(5000); // Sleep for 5 seconds
            System.out.println("Async task completed!");
           // return CompletableFuture.completedFuture("Async task completed!");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return CompletableFuture.completedFuture("" + Thread.currentThread().getName() + " Async task failed to complete!");
    }

    public void sample(){
        try {
            System.out.println(new Date() + " "+Thread.currentThread().getName()+" Started job");
            Thread.sleep(5000); // Sleep for 5 seconds
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        System.out.println("Async task completed!");
    }

}

-----------------------

package com.spring.kafka.KafkaTestConsumer2;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

@SpringBootApplication
@EnableKafka
@EnableAsync
public class KafkaTestApplication {

	public static void main(String[] args) {
		SpringApplication.run(KafkaTestApplication.class, args);
	}


	@Bean
	public Executor taskExecutor() {
		ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
		executor.setCorePoolSize(5);
		executor.setMaxPoolSize(5);
		executor.setQueueCapacity(500);
		executor.setThreadNamePrefix("GithubLookup-");
		executor.initialize();
		return executor;
	}
}

-----------------

spring.application.name=KafkaTest

spring.cloud.stream.kafka.binder.brokers=localhost:9092
spring.cloud.stream.kafka.binder.autoCreateTopics=false
spring.cloud.stream.bindings.fanEvent.destination=myKafkaTest
spring.cloud.stream.bindings.fanEvent.group=abc

#max num of records to fetch in a batch
spring.cloud.stream.kafka.bindings.fanEvent.consumer.configuration.max.poll.records=2

#time taken to finish the batch - ( (avg time taken to finish 1 job*max poll records)/max number of threads ) + overhead time
spring.cloud.stream.kafka.bindings.fanEvent.consumer.configuration.max.poll.interval.ms=600000

#session timeout cannot be greater than the range. 10 sec and 30 sec
spring.cloud.stream.kafka.bindings.fanEvent.consumer.configuration.session.timeout.ms=20000

#heartbeat should be 1/3rd of session timeout
spring.cloud.stream.kafka.bindings.fanEvent.consumer.configuration.heartbeat.interval.ms=6000

-----------------

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.6.6</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.spring.kafka</groupId>
	<artifactId>KafkaTestConsumer2</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>KafkaTestConsumer2</name>
	<description>Demo project using kafka to push and read</description>
	<url/>
	<licenses>
		<license/>
	</licenses>
	<developers>
		<developer/>
	</developers>
	<scm>
		<connection/>
		<developerConnection/>
		<tag/>
		<url/>
	</scm>
	<properties>
		<java.version>11</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
<!--		<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka</artifactId>
		</dependency>-->

		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-stream</artifactId>
			<version>3.2.6</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-stream-binder-kafka</artifactId>
			<version>3.2.6</version>
		</dependency>
		<!--<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka-test</artifactId>
			<scope>test</scope>
		</dependency>-->
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<excludes>
						<exclude>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
						</exclude>
					</excludes>
				</configuration>
			</plugin>
		</plugins>
	</build>

</project>


