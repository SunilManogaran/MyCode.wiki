types of class loaders  -> bootstrap , exstension , application

SAGA Pattern

how to make sure that one message is not being pulled for other kafka instances -> 


Consumer group -> consumer (3 numeber of instances) 

Kafka topic -> partitions (5 partitions)

Each partitions will have a messages in a offset number. 

Kafka will automatically assign that one instance to one partition , it means one instance can read one partition messages only. So that other instances will not read the same message from partition. Once 3 instances = 3 partition , 4 and 5 partition will be assigned to available instances.

https://stackoverflow.com/questions/68565621/kafka-topic-and-multiple-instances-of-a-microservice#:~:text=As%20per%20the%20question%2C,for%20that%20consumer(group).





design patterns
how will you create a object for immuatable clas () -> make class as final 
in java 8 , 

diff b/w streams vs annonyms class -> 

Anonymous class is an inner class without a name, which means that we can declare and instantiate class at the same time. A lambda expression is a short form for writing an anonymous class. By using a lambda expression, we can declare methods without any name


i have list of employee class and  in streams i wants to append comma with employee name -> 

String nameList= employeeList.stream().map(e -> e.getName()).collect(Collectors.joining(","));


 
functional interface 


try with resource which interface needs to be use 

thread pool --> 

ThreadPoolExecutor executor = (ThreadPoolExecutor) Executors.newFixedThreadPool(scheduleThreadCount);

			dataList.forEach(frFundsCache -> {
				String clientName = frFundsCache.getClientName();
				String fundId = frFundsCache.getFundId();
				String requestId = getRequestId(fundId);
				ScheduleDailyMonitor scheduleMonitorTask = new ScheduleDailyMonitor(clientName, fundId, currentPeriod,
						LOGGED_IN_USERID,CALLER_TYPE, requestId);
				executor.execute(scheduleMonitorTask);
			});
			executor.shutdown();
			if (!executor.awaitTermination(43200, TimeUnit.SECONDS)) {
				executor.shutdownNow();
			}


java 8 features
java externalization 
restcontroller vs controller
difference between hibernate and JPA
JPA how to connect 2 tables 

node js
await
promise

springboot steriotypes

jit 

How to create Optional object in java 8 

what is the use of it 

difference b/w no class found vs not able to load class 

try with resource which interface needs to be implemented  -> should implement the Closeable or AutoCloseable interfaces and override the close method:



---------------------------------------

Function and perdicate -> Predicate is a functional interface, which accepts an argument and returns a boolean. 

compleatable future -> What's a CompletableFuture? CompletableFuture is used for asynchronous programming in Java. Asynchronous programming is a means of writing non-blocking code by running a task on a separate thread than the main application thread and notifying the main thread about its progress, completion or failureMan

flat map -> java 8

SAGA design pattern --> 
The Saga Pattern is as microservices architectural pattern to implement a transaction that spans multiple services. A saga is a sequence of local transactions. Each service in a saga performs its own transaction and publishes an event. The other services listen to that event and perform the next local transaction.

Controller vs rest controller 

concurrent hash map vs hash map 

String initializer 

method reference 

dependency injection and IOC container 

@Required annotation 

Importatnt ->  @Component, @Repository, and @Service annotations be used interchangeably in Spring or do they provide any particular functionality besides acting as a notation device?

@componentscan  -> 
The @ComponentScan annotation is used with the @Configuration annotation to tell Spring the packages to scan for annotated components. @ComponentScan also used to specify base packages and base package classes using thebasePackageClasses or basePackages attributes of @ComponentScan

perdicate 


filter unique recs from the list 

take common recs from the 2 list by streams

find the 2nd largest number from the array

try with resource code 

how to handle exception if microservice is down 

@restcontroller vs @controller 

how to create constants 

remove the value in map

multithreading threadpool code 

what is the use of optional


Singleton class 


------------------
 
 Association 
 Composition
 Aggeration 
 
 -----------
 
 constructor overloading 
 
 ---------------------
 
 how to set particular index value at Set 
 
 ----------------------------
 
 Use of string immutable 
 
 ----------------------------
 
 concurrent hash map vs tree map 
 
 functional interface vs abstract class 
 
 many to many mappings in jpa 
 
 what is System.out.println
 
 How to set memory in runtime commands for java application 
 
 
------------------------------------------ 
 
  circular dependency 
 
 impotenous , Put and Post method diff 
 
 find the second largert number in array 
 
 circular array search the element and find the index
 
 get session and open session diff 
 
 concurrent hash map vs hashmap 
 
 memory management in jvm 
 
 covariant return type 
  
tree set searching complexity 

kafka uses 

alternative for kafka 

why kafka is speed 

dead lock 

priority quque 

design patterns 

what is composite sec key and how to implement 

executors 

arraylist structure 

jwt token 

spring security 

concurrent hashmap vs hashmap 

rest controller vs controller 

singleton vs prototype 

soap vs rest

OIDC session 

docker 

completable future vs future 

list of thread pool 

executors 

hash collision 

future.get is blocking or non blocking 

soap can be secured ? 

stringbuffer can be used as hash map key ? 


JAVA :

	StringJoiner : 
			
				StringJoiner s = new StringJoiner(", ");   //StringeJoiner object  
				s.add("Hello");    //String 1   
				s.add("World");    //String 2  
				System.out.println(s.toString());  //Displays result 
				
				
	Collectors.joining() :
	
				List<String> liststr = Arrays.asList("abc", "pqr", "xyz"); //List of String array  
				String str = liststr.stream().collect(Collectors.joining(", ")); //performs joining operation  
				System.out.println(str.toString());  //Displays result  
				
				
	Pattern.Matches : 
	
				
				
				
	Why Throw : 
	
	Why Throws : 
	
	
	Thread Pool ; 
	
	
What is normalizsation 

why kafka is very fast 

what are all the alternative of kafka 

when do we need to use Kafka

what is composite key 

what is the use of primary key 

what is the thread pool size and how its working 

Convert list to sublists dynamically 

what will return collections.synchronize 

how to make collections synchronize = Collections.synchronizedCollection(list);

can we remove the element from the list while processing in the loop 

what is container and how its working 

how to set the java heap size and how its working 

spring security 

how certificate is working 

what is the use of public key and private key in microservices 

how kafka is working 



what is circular design pattern 

what is functional interface 

reverse a String in java 


@Component is the top-level generic annotation that makes the annotated bean be scanned and available in the DI container.

@Repository is a specialized annotation and it brings the feature of converting all the unchecked exceptions from the DAO classes.

@Service is a specialized annotation. it does not bring any new features as of now but it clarifies the intent of the bean.

@Controller is a specialized annotation that makes the bean MVC aware and allows the use of further annotations like @RequestMapping and all such.





 
 ====================================
 
 BNP Paripas : 
 
 How the login works from front end to backend (Token generation , Token validation , Scope , Refresh)
 
 Session storage and local storage how the token is getting saved 
 
 How the multiple api's going after validation of user with token and where that token is stored 
 
 where the user id is stored for token generation and validating user 
 
 Angular component life cycle 
 
 How its interact with one component to another 
 
 Async code in Angular 
 
 in java what is the use of Put and post , can post can do the operation of put and get ? and then what is the use of get and put seperately 
 
 Difference b/w PUT and POST 
 
 Soap vs Rest 
 
 @Component vs @Repository 
 
 @Component vs @Service 

 We can convert int to Double directly by = operator , no need to do anything extra . We can perform math operations by int to Double

There is nothing to do extra because lower type can be converted to higher type implicitly. 


Inside static methods (including main) we cannot use the non static member which declared outside. 

Inside static methods (including main) we can declare the new final variables inside .

Whenever more than one overloaded methods can be applied to the argument list, the most specific method is used.

In this case either of the methods can be called when passing null, since the "null type" is assignable to both Object and to String. The method that takes String is more specific so it will be picked.
 =======================================
 
 
https://www.baeldung.com/cs/http-get-vs-post#:~:text=The%20GET%20and%20POST%20methods,send%20data%20to%20a%20server.





Ideas2IT : 

Microservices disadvantages 

Find the longest sequence of array

Find the left elements of tree node 


How to test private methods -> we can use reflection but better to avoid test the private methods for access contract 
PUT vs POST 
------------
Safe methods : GET

UnSafe Methods : PUT , POST , DELETE

IDEMPODENT METHODS (skip the duplicate requests) : PUT , DELETE 

NON-IDEMPODENT METHOD : POST 

PUT VS POST : Put is used to change the existing resource and create a first time if not exists. And PUT method is IDEMPODENT which means if we pass the same request multiple times , server will skip the duplicate requests and only one time request will happen.

Post is used to create a entry in the source , its a non IDEMPODENT which means if we pass the same request 2 times it will actually call the server request and insert the data 2 times.


when post 2 times will it recreate 2 times api call will go

How to change the scope of bean 
limit 9 
communicate microservices with each other async and sync 
how to deploy the micro services with other servers 

HashMap and HashList improvements in Java8 
--> https://dip-mazumder.medium.com/how-hashmap-internally-works-in-java-8-e72bb8697e06

What is the advantage of using oracle db over mysql
Docker decompose 
Spring security 



SAGA Design pattern 
Future vs completable future 
Print prime numbers 
Kafka how to reset the offset numbers 


Walmart final round:
 
What is consistency hashing algo? 
What is database transactions ? 
What is ACID properties ?
What is cache evict ? 
When user update anydata what should do first cache or actual db?  
