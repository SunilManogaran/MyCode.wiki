package com.spring.kafka.KafkaTest.consumer;

import com.spring.kafka.KafkaTest.model.KafkarMessageList;
import com.spring.kafka.KafkaTest.repository.MessageRepository;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class Consumer {

    @Autowired
    MessageRepository messageRepository;

    @KafkaListener(topics = "${myapp.kafka.topic}",groupId = "xyz")
    public  void consume(KafkarMessageList kafkarMessageList, @Header(KafkaHeaders.OFFSET) String offset){
    log.info("Message received by consumer xyz : message {} and offset {} --->  " , kafkarMessageList.toString(),offset);
    messageRepository.setKafkamessageList(kafkarMessageList.getKafkaResponseList());
    }

   /* @KafkaListener(topics = "${myapp.kafka.topic}",groupId = "xyz")
    public  void consumeNext(String message){
        log.info("Message received by consumer ---> {} " , message);
        System.out.println("messageRepository consumer " + messageRepository.hashCode());
        messageRepository.setMessage(message);
    }*/

}



----------------------------
package com.spring.kafka.KafkaTest.controller;

import com.spring.kafka.KafkaTest.consumer.Consumer;
import com.spring.kafka.KafkaTest.model.KafkaResponse;
import com.spring.kafka.KafkaTest.producer.Producer;
import com.spring.kafka.KafkaTest.repository.MessageRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class KafkaRestController {


    @Autowired
    Producer producer;

    @Autowired
    Consumer consumer;

    @Autowired
    MessageRepository messageRepository;

    @GetMapping("/send")
    public String sendMsg(
            @RequestParam("msg") String message) {
        producer.sendMessage(message);
        return "" +"'+message +'" + " sent successfully!";
    }

    @GetMapping("/getAll")
    public List<KafkaResponse> getAllMessages() {
        System.out.println("messageRepository controller " + messageRepository.hashCode());
        return messageRepository.getKafkamessageList() ;
    }
}


---------------------------------------------------

package com.spring.kafka.KafkaTest.model;

import lombok.Data;

@Data
public class KafkaResponse {

    private String name;
    private int age;
    private String company;
    private int salary;

}


------------------------------------

package com.spring.kafka.KafkaTest.model;

import lombok.Data;

import java.util.List;

@Data
public class KafkarMessageList {

    private List<KafkaResponse> kafkaResponseList;
    private String status;

}

--------------------------------------

package com.spring.kafka.KafkaTest.model;

import java.io.IOException;
import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Deserializer;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.json.JsonMapper;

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

------------------------------


package com.spring.kafka.KafkaTest.model;

import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Serializer;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.json.JsonMapper;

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


-----------------------


package com.spring.kafka.KafkaTest.producer;

import com.spring.kafka.KafkaTest.model.KafkaResponse;
import com.spring.kafka.KafkaTest.model.KafkarMessageList;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

@Component
@Slf4j
public class Producer {

    @Autowired
    private KafkaTemplate<String, KafkarMessageList> kafkaTemplate;

    @Value("${myapp.kafka.topic}")
    private String topic;

    public void sendMessage(String message){
        log.info("Sending messages ----> {} " ,  message);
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
        kafkaTemplate.send(topic,kafkarMessageList);
        kafkaTemplate.send(topic,"KEY1",kafkarMessageList);
        kafkaTemplate.send(topic,"KEY2",kafkarMessageList);

    }
}


--------------------------------------


package com.spring.kafka.KafkaTest.repository;

import com.spring.kafka.KafkaTest.model.KafkaResponse;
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


-------------------------------


package com.spring.kafka.KafkaTest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.kafka.annotation.EnableKafka;

@SpringBootApplication
@EnableKafka
public class KafkaTestApplication {

	public static void main(String[] args) {
		SpringApplication.run(KafkaTestApplication.class, args);
	}

}


-------------------------


server:
  port: 9090

spring:
  kafka:
    producer:
      bootstrap-servers: localhost:9092
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: com.spring.kafka.KafkaTest.model.MessageSerializer

    consumer:
      bootstrap-servers: localhost:9092
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: com.spring.kafka.KafkaTest.model.MessageDeSerializer

myapp:
  kafka:
    topic: myKafkaTest

---------------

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
	<artifactId>KafkaTest</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>KafkaTest</name>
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
		<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka</artifactId>
		</dependency>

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
			<groupId>com.fasterxml.jackson.datatype</groupId>
			<artifactId>jackson-datatype-jsr310</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka-test</artifactId>
			<scope>test</scope>
		</dependency>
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

