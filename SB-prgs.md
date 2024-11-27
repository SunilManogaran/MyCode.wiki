Spring Boot Prc : 
Hello World	
Sample for Configuration annotation 
Project with application YML 
Project with profiling 
Project With Logging 
Project With AutoWired
Building Restful Webservices (GET,POST,PUT,DELETE with pathparms,requestparam,requestbody)
Responseentity with status and response 
Excepting Handling with Custom Exception
Spring Service Components 
CORS
CORS SAMPLE
Spring Boot With Rest Template (All scenarios)
Spring Boot File Handling
Spring Boot Scheduling CRON JOBS
Building EUREKA server and registering the service
Zuul Gate way service
Gate way Pre processor and Post processor
Hystrix
Spring Boot With Feign Client
Cloud Configuration server and using from the service
Actuators
Admin server and client
Enabling Swagger2
Tracing logs 
String to JSON , JSON to String
Spring Boot with reading JSON files 
Parallel Calls
Docker
Sending Email and medimpact format
Spring Boot with DB all cases like select , delete , update , Procedures , 2 DB cons , Cursors 
Spring Boot with cache redis and all
Spring Boot with OAuth2 
Spring Boot with unit and integration testing
Spring Boot with SOAP
Spring Batch Process
Complete Spring Boot like medimpact project
	
	
LoadBalancer cmts and flow
Jenkins 


Notes: 
 When your building the SB application , the main class spring application class should be out of all the packages , then only it will scan the components and configurations. 
 If your creating the some class and that class you want to be auto wired then that class should be mentioned as @service or repositary or you need to configure in configuration class.
 
  @Component │ generic stereotype for any Spring-managed component │ Can be used for POJO class


If you want to autowire any class , that class should be mentioned as one header like @Component ,@Repository, @Service, @Controller or else you need to configure in configuration class . 

If one class having method which is having autowired objects functions , that method should be called by other class with autowired that class . you can't call by new key word of that class. 
 
 Spring Boot always loads application.properties. By default, if YAML is used, then files with the ‘.yml’ extension are also added to the application.properties list.
 
 If the same properties has been mentioned in application.properties and application.yml then it will take properties from application.properties. 
 
 For Consuming the properties from application.ymls or application.properties to classes we need to mentione @Value(${"property.name"})
 
 Whatever fields or objects ur doing by Annotation in one class , that class should be autowired in another class to use those. Then only u can consume those features/values. By using new key word u cannot use those. because new key word is getting from heap memory. Examples : @Autowired obects, @Value fields. these things should be used by other class with @autowired of that class. can't use by new key word object . 
 
 When ur running ur application in server (nohup java -jar cms-service.jar --spring.profiles.active=prod --server.port=8016 ),u can set the properties via comment line, these properties will overwrite the properties from the application and finally the commant properites will be used for the application, remaining properites can be used from application properties.

While profiling if the prod is the environment, it will see first -prod.yml or -prod.properties files then if the particular properties are not available there then it will look into local.yml or properties files . And another case is as mentioned above if i am mentioning the particular property from command line then it will set and it will not look any where. 

In simple words, First priority is command line properties, then spring.profiles.active env property and yml files then local properties.  
 
 protected static Logger logger1 = Logger.getLogger(ApplicationWithLogsApplication.class.getName());
	logger1.log(Level.INFO, "fasfasfsf"); 
	
 For Building the rest apis in spring boot --> we need to use @pathvariable , @requestparms but building api's in restful web services you need to use @pathparms, @queryparms .

 If you mentioned one path variable in api and noted as required false but it will not work , then also u should provide the pathvariable in api while hitting . To overcome this issue u need to mention the api like RequestMapping(value={"/getpathparams","/getpathparams/{id}","/getpathparams/{id}/{sales}"}
 
 required false/true will work for request params and will not work for pathparams. 
 
 Requestparm and pathvariable are related to the API's appending . RequestParm and RequestBody are don't have any relation. If you mention anything as RequestBody then u need to pass it from body in postman.
 
 @RequestHeaders are used to get the authorization token and Content-Type. ex :@RequestHeader ("Content-Type"). Also u can get the authorization from Authentication auth = SecurityContextHolder.getContext().getAuthentication();  line in controller.
 
 you can set api with all inputs @pathvariable, @requestparam, @requestbody. In this @pathvariable and @request parm and all you need to pass via api. @requestbody you need to pass in body. 
 
 @ModelAttribute and @RequestBody both are same will bind the values from form to object and keep while comes to requesting the url. but requestbody will take values in JSON and ModelA will take as key value pair.
 
 @ModelAttribute u need to pass all object values in query string in api. ITs like bulk of @requestparms . 
 
 @requestAttribute not in use, so no need to worry about that.
 
 To set mediatype : you need to use consumes to set the mediatype as MediaType.APPLICATION_JSON_VALUE or MediaType.APPLICATION_XML_VALUE for request. If u want to set the mediatype for response you need to use produces key word.  Example : @RequestMapping(value="/getbody/{id}" ,produces = { MediaType.APPLICATION_JSON_VALUE }, consumes = MediaType.APPLICATION_XML_VALUE)
	
 for consumes or produces if u used the MediaType.APPLICATION_XML_VALUE then u need to add the Requestbody model class header as @XmlRootElement. And while sending request u need to use the root element name as model class name and fields correctly.

 SpringBoot restapi's will support get method with requestbody, but other servers and languages will not support get method with requestbidy.
 
 While creating api's , u cannot create the same api again. There should be some different with GET or POST methods.
 
 The methods ur creating in the api's , u cannot create the same methods in the api's , there should be some different in method params or method name.
 
 While creating api's its better to use POST method for using requestbody. While sending request in url u can use the GET method.
 
 While Handling exception , we need to create the own exception class which extends runtime excetpion and create the controlleradvice class and provide the exceptionhandler methods. those exception methods can be used globally.
 
 CORS --> When we create an API and that api is going to use by web appliactions then we need to mention the @CrossOrigin("*") in the controller then only it will show in the Access-Control-Allow-Origin: in the UI. Whatever we put in the Crossorgin that should match with the domain then only our api calls will go. atleaset * should be there. If we need to use particular cross origins more than one need to add this header allowedHeaders="*".. EX : @CrossOrigin(origins={"http://localhost:8080","http://localhost:8090"},allowedHeaders="*")
 
 If we need to redirect to html file from api call, need to add thymlyfe dependency and add html file in static folder.
 
 If i am using @requestparm , i can send the values by either query string in api or form data. if both send it will recive values as " , " seperated. i can receive the files via request param in api, but we cannot send the file via query string in api. we can send only by formdata as file. Also we cannot send the file and that needs to convert as pojo in requestparam. we should use requestpart for that conversion from file to pojo.
 
 GET api is u can create and consume only by pathparams and requestparams only. U cannot create/consume for Form data and urlencoded. 
 
 Rest Template : 
 
 When consuming the api via rest template need to check follow points : GET or Post , requestparm and pathparm is there or not , what is the header , in body what need to send , what is the response type.
 If the api return list then need to use ParameterizedTypeReference to map that response list with list of model . you can send the normal list also but it will not map with the list<model>, it will return default list<Hashmap>. So its better to use ParameterizedTypeReference when its returing list. 
 If the api returns json we can map that in responsebody with Hashmap or else based on response we can create the pojo and assign.
 When the api is having headers like urlencoded and formdata then we should use multimap for input data, pojo class will not work for this case.
 Multimap is best for all kind of data input for api.
 In get api u no need to pass the body in httpentity only headers is enough.
 
 @RequestPart is used to convert the input file from request to pojo object .Ex : @RequestPart("formValues") SelfServiceFormModel selfservicemodel
 If you create the api with multipart then u need to send the files with form data , u cannot send other input with requestbody, that time requestpart will use , u can send the input as file and convert as pojo.
 or else u can get the input as string and convert as pojo with file api in below code : 
 JSONParser parser = new JSONParser();
	JSONObject json = (JSONObject) parser.parse(data);
	ObjectMapper mapper = new ObjectMapper();
   Values datas = mapper.convertValue(json, Values.class);


if ur using scheduler , first u need to set enablescheduling in springboot application. then use service or other class to create the method with annotated with Scheduled . u can use cron to set the timing that should be 6 params. u can use fixed rate to set the fixed timing to run. also set the inital delay to run after run particular time. fixed delay is used to run the iteration from the particular timing from the previous response.

The diff b/w fixed rate and fixed delay is the fixed rate is used to run the fixed timing , if the method taking 5 secs to complete is work, but the fixed rate is 2 sec then every 5 secs it will run, because the response timing is > than the fixed rate. if we use the fixed delay 2 sec for the same method it will run every 7 sec. because it will take 2 sec extra from previous response.

The scheduler method should not return anything else it will stop.

u no need to call the scheduler annotated method to invoke , it will start when application appliaction if enable scheduling is on 
If u want to secure the entire application with basic authentication 

https://www.baeldung.com/spring-security-basic-authentication

To secure your application with basic authentication 2 ways : 
 1. you need to add spring-boot-starter-security dependency and u need to add the username and pwd in yml file then all the api's will be restricted by this user name and pwd . while accesing browser it will ask this user name and pwd. U cannot do particular api for authenticate and grand for all .
 2. you need to add spring-boot-starter-security dependency and u need to overwrite the configuration files with security methods . the main advantage of this case is u can group the users in admin and user level, and authenticate the particular apis with only admins and only user and granting for all. 

To access the api with basic authentication in rest template in 2 ways;
 1. If the api is secured with basic authentication then u need to convert the user name and pwd in base64 convertor like Base64.encode method , but for this method we need to add spring-boot-starter-security dependency and security.basic.enabled=false in application yml. if we didnot mention the security.basic.enabled=false in application yml then resttemplate application also will be authenticate and will not call by directly.
 2. If the api is secured with basic authentication then u need to convert the user name and pwd in Base64.encodeBase64(plainCreds.getBytes()) , so no need to add any dependency, it will consume directly. 

Note : If the api is authenticate in basic and this api will show result in browser not like response, then u can use directly ex: ur have ereka server with user name and pwd security then ur registering the application in ureka server, that's act in the browser so u can mention the api as http://miuser:mipwd@localhost:8761/eureka/  to register. no need to use base64 or resttemplate. if u want response from the api then only u need to use resttemplate , if ur registering or inserting the application u can use directly .

EUREKA Discovery Server : 

1. You need to add eureka-server dependency
2. Add @EnableEurekaServer annotation in application
3. In the yml files u need to add eureka properties. the important property is eureka.server.enableSelfPreservation=false, by default its true, but we need to make it false. then only if in the eureka servers any application is down it will de-register the application from the eureka server.
4. If u want to secure ur eureka server u need to add spring-boot-starter-security dependency and u need to add the username and pwd in yml and for securing the eureka server the spring boot application version is best with 1.5.10.RELEASE and it will support Edgware.SR2 cloud version. 

Register Application in Eureka server : 

1. Add eureka-client dependency
2. Add @EnableEurekaClient annotation in application
3. In the yml files u need to add eureka properties to register with eureka server . in the yml to register with server u need to add /eureka at the end of ur eureka server host . ex : localhost:8761/eureka/ and if ur eureka server is secured then u need to mention the user name and pwd like http://miuser:mipwd@localhost:8761/eureka/


Zuul Gateway : 

Its used to proxy the apis and convert the multiple nodes into single api via service id through eureka.

1. Add spring-cloud-starter-netflix-zuul dependency
2. Add @EnableZuulProxy annotation in application
3. The Zuul server should be register with the same discovery server , so In the yml files u need to add eureka properties to register with eureka server . in the yml to register with server u need to add /eureka at the end of ur eureka server host . ex : localhost:8761/eureka/ and if ur eureka server is secured then u need to mention the user name and pwd like http://miuser:mipwd@localhost:8761/eureka/
4. PRE FILTER : In pre filter implementation we need to extends the zuulfilter and overrite the methods. In pre filter u can get the request params or get the token for api and check the conditons and u can set the response ur wish without going to the microservices. pre filter we will not most cases its better to use invidual microservices.  
5. POST FILTER : In Post filter implementation we need to extends the zuulfilter and overrite the methods. In this filter we can get the final response from microservices and overrite with custom response structure, also we can handle the error globally . It will use if we consume the third party apis and getting the response so we can change like our custom reponse by zuul. Post filters are most use ful for error handling particular api response changes and all.
6. In Gateway can globally set the cors headers and cors origins but unfortunatlly for us it is not working . 
7. predicates is the application param which is used for matching HTTP requests using headers, methods or parameters
8. ZUUL gateway can proxy to multiple apis via one api, but didnot tested research need to do.

RIBBON :  

* Its used to loadbalance the urls and give as single api.
* If one service want to communicate with other service which is running on multiple nodes without eureka and gateway then we need to use ribbon(spring-cloud-starter-ribbon) and mention the properties in yml file.
* If two services are connected with eureka and communicate with each other by service id then just LoadBalancerClient will help to contact via service id and eureka client internally use ribbon or u can use normal rest template with load balanced for contact 2 services only if they are connected with eureka.
* If one service is registered with eureka and want to communicate with third party multiple apis then u need to make ribbon - eureka -false then use as first point.
* Zuul gateway is proxying the services by service id, so when the api calls the zuul will contact the eureka and eureka will list of server details for the service id , the zuul internally use the ribbon and select the node.
* Feign client is used to contact each other services via service id and those services should be regiested with eureka , and this will internally use ribbon setup. its advanced method of 2 point which is using the rest template.
* If one service is registered with eureka and want to communicate with other service which registered in eureka also want to communicate third party multiple apis then we need to make false for the particular eureka as false , Did not try need to research.


1. Ribbon is used for if any services are connected with service id through eureka , when the api calls the service will contact the eureka service to get the details of the service id which registered ,Eureka will give the list of ip and weight of nodes for the service id, Then ribbon concept will work and select the node to contact.
2. if one Microservice wants to communicate other Microservice it generally looks up the service registry using DiscoveryClient and Eureka server returns all the instances of the calling Microservices to the caller service. Now it is Caller service headache which instance it calls. Here Client side Load balancing stepped in. Client side Load Balancer maintains Algorithm like Round robin or Zone specific by which it can invoke instances of calling services. The advantage is as Service registry always updated itself if one instance goes down it removes it from its registry so When Client side Load balancer talks to Eureka server it always updates itself so there is no manual intervention unlike server side load balancing to remove an Instance.
3. Its a client side load balancing
4. It will use round Robbin design pattern
5. If ur feignt client then it will interact the rest api via service id, the ribbon is used internally in feignt client.
6.Internally, Zuul uses Netflix Ribbon to look up for all instances of the service from the service discovery (Eureka Server).if want to change the setup to interact with eureka to get the node details for the service id then u need to override the ribbon methods and ribbon configuration.
7. Another advantage of ribbon is if two micro services to interact each other without registered with Eureka server then ribbon takes the place and u can interact. 
EX: https://www.baeldung.com/zuul-load-balancing , http://javaonfly.blogspot.com/2017/08/microservices-tutorial-ribbon-as-load.html?m=1,https://dzone.com/articles/spring-cloud-netflix-load-balancer-with-ribbonfeig


HYSTRIX : 

Hystrix is a library from Netflix. Hystrix isolates the points of access between the services, stops cascading failures across them and provides the fallback options.

Its used to maintain the fall back mechanism.
Its using circuit breaker pattern.
It can maintain the service timeout and based on timing of api call and return the failure response.
It will also increase the latency of the api.
U need to add spring-cloud-starter-netflix-hystrix dependency and add @EnableHystrix annotation


For example, when you are calling a 3rd party application, it takes more time to send the response. So at that time, the control goes to the fallback method and returns the custom response to your application. 

The exception handling is doing their work only based on api response. But hystrix is doing the work without getting the response based on timing of api call it will give the fallback response.

* if 2 services are interconnected with eureka then u can use loadbalanced rest template for communicate with service id. Also it will use if there is third party api is running in multiple nodes via ribbon.
* if 2 services are interconnected with eureka then u can use LoadBalancerClient for communicate with service id. Also it will use if there is third party api is running in multiple nodes via ribbon.

U can use loadbalanced rest template or LoadBalancerClient or Feign for communicate the service with eureka service id and third party apis.


FEIGNT CLIENT : 

Feignt client is used to make easy way to connect the rest apis. 

Feign is a declarative web service client. It makes writing web service clients easier. To use Feign create an interface and annotate it. ... Spring Cloud integrates Ribbon and Eureka to provide a load balanced http client when using Feign.

While using feign client u need to add spring-cloud-starter-feign dependency and add @EnableFeign
Its advanced approach of rest template. 
Clients annotation.

By using the feign client u can  do following things : 

1 ) U can communicate with other service if 2 services are registerd with eureka. 

		u need to add interface and add the name of service id which u r going to connect. this and that service should be registered with eureka. ex: @FeignClient(name="Eureka-Client2") and provide the api details in the method . and autowire the interface and call .

2 ) U can communicate with third party api 
			
		u need to add interface and add the url of the third party api and u can give some name to that which u r going to connect.  ex: @FeignClient(name="external",url="http://template:8090") and provide the api details in the method . and autowire the interface and call .

3 ) U can communicate with third party api's if u want to load balance the multiple nodes . 

		u need to add interface and add some name to the feign to connect without any url .ex :  @FeignClient(name="template1") and this name should be mentioned in the yml file to give the list of urls to run and loadbalance also make sure u should make ribbon.eureka.enabled=false.
		

If u provide name and url in the feign client the first priority is url to connect . if u put only name it will try to connect with eureka if eurka enable is false then it will check in yml to get the list of servers.

The feign is internally using the ribbion to loadbalance the url.

Its best to use the feign client and its taking the headers and token from the parent api call of the service.

An SSL Certificate (Secure Sockets Layer), also called a Digital Certificate, creates a secure link between a website and a visitor's browser. ... If you sell products or services on your website and accept credit cards online, you need an SSL Certificate for website security.

CONFIG SERVICE : 

Its used to get the centralized configuration from git or file system for the all microservices. 

For creating the config server we need to add spring-cloud-config-server dependency and need to add @EnableConfigServer and need to add bootstrap.yml file, this file will run before all configurations/properites execute . 

In bootstrap file we need to add git uri and user name/pwd to connect and mention the path(folder name) to connect to git . The configurations properties should be alined and clear space if we miss any space the configuration server will not work. 

U can also mention the git uri as ssh url and private key but this will work only in servers not in local.

If u want to connect to local file system then u no need to add any configurations for git but u should mention the spring.profiles.active is native . 

But the microservice servie id name and configuration properties file should match . 

For creating microservice to use config server u need to add spring-cloud-starter-config and spring-boot-starter-actuator dependency.and create bootstrap file to mention config url to connect . if u r running in local u can mention the config server local host name. because it will not fetch from discovery from local.

if the config server running in server u can register in discovery and in the config client also register in the discovery and u can fetch the config by service id of config.

The config server will run in one time , if we change in git u need to restart the config as well as the respective microservice or u can refresh the microserviceby actuator. But actuator will not work if the DB config details are changing. so its better to restart the config and microservice.

Actuators are used to refresh the microservice without restart the config service if there is any change in GIT.

Property File FLOW : 

If ur micro service connected with microservice through git . then it will load properties by below flow and take properties as below : 

If ur micro service reading the properties from git configuration folder : 

If ur running ur micro service in default profile : 

(Configuration folder ) Application.YML  -->(Configuration folder )  MicroServiceName.YML --> MicroServic Local application YML file. This is the flow . it will read the properties from yml in this order and it will add the properties from all the yml. If the same field available from all the yml files then it will priority to MicroServiceName.YML file , it will not take from local or git application yml file. 

If the same property is available in above all files then it will give priority as below : 

(Configuration folder ) MicroServiceName.YML > (Configuration folder ) Application.YML > MicroServic Local application YML file

If ur running ur microservice in dev profile : 

(Configuration folder ) Application.YML --> (Configuration folder ) MicroServiceName.YML --> (Configuration folder ) Application-dev.YML	--> (Configuration folder ) MicroServiceName-dev.YML --> MicroServic Local application YML file.it will read the properties from yml in this order and it will add the properties from all the yml. If the same field available from all the yml files then it will priority to MicroServiceName-dev.YML file , it will not take from local or git application yml file. 

If the same property is available in above all files then it will give priority as below : 

(Configuration folder ) MicroServiceName-dev.YML > (Configuration folder ) Application-dev.YML > (Configuration folder ) MicroServiceName.YML > (Configuration folder ) Application.YML > MicroServic Local application YML file


MAIN ADVANTAGE OF CONFIG SERVER : 

If you have 10 micro services all are connected to the config server and if want to set the property for all micro services means then u can set in the application.yml in the configuration folder. This is irrespective of all environment. so all micro services will read the application.yml in configuration folder by default by all environment and will be set globally.

If u want to set property to 10 micro services for only dev profile then u need set the property in  application-dev.yml configuration folders. 

ADMIN Server : 

Spring Boot Admin Server is an application used to manage and monitor your Microservice application.
 
Add spring-boot-admin-server and spring-boot-admin-server-ui dependency and add @EnableAdminServer for amke admin server. and register with eureka server .

In micro services u can also add admin client client and actuator dependency but thats not mandatory. If the admin server and all micro services are registered with same eureka server then the admin will fetech the micro service details by eureka server . No need to add any dependency or annotation. 

But if u want to use /shutdown or /restart features for ur microservice then u need to add below peoperties in application.yml file : 

endpoints:
  restart:
    enabled: ${ENABLE_RESTART:true}
  shutdown:
    enabled: ${ENABLE_RESTART:true}
    sensitive: false
  health:
    sensitive: false

And if u want to use /restart feautre then u need to add below properties as well : 

management: 
   security:
     enabled: ${MANAGEMENT_SECURITY_ENABLED:false}  

/shutdown , /health, /restart features only work if ur micro service has actuator dependency . 	So its better to use actuator dependency.  

So whenever ur creating micro service its good practice to add actuator dependency and above features properties also can add. 

Also Admin server can configure with mail to send the notifications if any service is down or offline.

SWAGGER :

Swagger2 is an open source project used to generate the REST API documents for RESTful web services. It provides a user interface to access our RESTful web services via the web browser.

For getting Swagger documentation u need to add springfox-swagger2,springfox-swagger-ui dependency and add @EnableSwagger2 annotation in the appliaction.

And add Docket bean and apiinfo packages in the configurations. 

U can mention the @API for swagger name for the class level , @ApiOperaton for method level , @ApiResponses for response level, @ApiModelProperty for models. 

These are all for invidual micro service swagger documentation. 

From Gateway if u want complete swagger for all micro services which are all connected to eureka . then u need to add the same 	maven dependency and @EnableSwagger2 annotation and add SwaggerResourcesProvider class and add list of service id which connected from the gateway .but this will not work in local 

For getting global swagger from gateway its better to use medimpact gateway project sample, because local sample gateway is not reflecting.

JSONtoString and StrintoJSON : 

There are multiple type of jsonObjects , like org.json, org.simple.json , com.google.gson.JsonObject

Above all types can easily convert JsonObject to String by jsonObject.toString.

To convert JsonString to JsonObject its best to use Gson type : 
Gson g=new Gson();
JsonObject json=g.fromJson(j, JsonObject.class);

Also U can convert JsonString to ModelClass directly by Gson : 
Gson g=new Gson();
Details d=g.fromJson(j, Details.class);		 
 
There are multiple ways to convert from String to Json  : https://codippa.com/how-to-convert-json-string-to-json-object-in-java/

toconvert Model class to JsonObject : 

Gson g=new Gson();
String modelString=g.toJson(ModelObject);
JsonObject kas=g.fromJson(modelString, JsonObject.class);

Readfile from microservice Resoure Folder: 

Gson g=new Gson();
Map<String,Object> map=new LinkedHashMap<String,Object>();
Reader reader=new InputStreamReader(ReadingFile.class.getResourceAsStream("/json/"+"sample"+".json"));
map=g.fromJson(reader, Map.class);

Find a classpath of the image or file : 
ClassPathResource classPathResource = new ClassPathResource("100087.jpg");
helper.addInline("100087.jpg", classPathResource);
				
Docker : 

First u need to create the Dockerfile as D capital in inside application. And mention the commments and run.
No need to add any plugins and all it will take automatically if docker engine is runs.

To create a docker image : docker build -f Dockerfile -t sample-docker .
To run the docker image : docker run -p 8017:8017 sample-docker

Mail: 
helper.settext(content,true) --> here true means the content is html and mail the content as html page. 
And template engine is processing the html file and that file should be in templates folder. 

To return html file from spring boot Follow below steps : 

Must put the html files in resources/templates/
Replace the @RestController with @Controller
Remove if you are using any view resolvers.
Your controller method should return file name of view without extension like retunrn "index"
Include the below dependencies.
pring-boot-starter-thymeleaf
--------------------
Note : if ur using thymeleaf dependency then all html files should be in template folder . 
 
And in controller if i am returning sample.html means that file should be in static folder, if its returing sample then that can be in template folder. this is my understanding. if any error comes put in both folders . 

All JavaBeans are POJOs but not all POJOs are JavaBeans.

A JavaBean is a Java object that satisfies certain programming conventions:

the JavaBean class must implement either Serializable or Externalizable;
the JavaBean class must have a public no-arg constructor;
all JavaBean properties must have public setter and getter methods (as appropriate);
all JavaBean instance variables should be private.

DAO is a class that usually has operations like save, update, delete. Whereas the DTO is just an object that holds data.

The advantage of DTO layer is that it adds a good deal of flexibility to the service layer and subsequently to the design of the entire application


DB : 

First u need to add spring-boot-starter-jdbc dependency to connect DB (Mandatory) and then u need add respective DB dependency.

U need to mention the Datasource details in the application properites. 

Then u can directly autowire the JDBCTemplate, then u can use. 

JDBCTemplate.query for select query and get the results , JDBCTemplate.update for update,delete,insert the DB.

To get the result from DB :

 1) ResultSetExtractor: 
            JDBCTemplate.query(query,new ResultsetExtractor <<List<POJO class>>>){
			  public List<Employee> extractData(ResultSet rs) throws SQLException,  
            DataAccessException { }
			}


 2) Row Mapper (preferred) : 
			RowMapper saves a lot of code becuase it internally adds the data of ResultSet into the collection.

			emplate.query("select * from employee",new RowMapper<Employee>(){  
    @Override  
    public Employee mapRow(ResultSet rs, int rownumber) throws SQLException {  
        Employee e=new Employee(); 


		
JDBCTemplate.query (Query) 
JDBCTemplate.query (Query, new Object[](parms)) - for preparestatement 

JDBCTemplate.Update (Query) 
JDBCTemplate.Update (Query, new Object[](parms)) - for preparestatement  

To call Stored Procedure with returns data: 

U need to get the connection from the JDBCTemplate and use callablestat=conn.prepareCall("CALL sys.get_product_id2 (?)");
and execute the callablestat and get the results from rs=callablestat.getResultSet(); 

To call Stored Procedure with returns CURSOR: 

U need to get the connection from the JDBCTemplate and use callablestat=conn.prepareCall("CALL sys.get_product_id2 (?)");
and execute the callablestat .


Using 2 DB connection in application : 

If you want to use 2 Db connection follow below steps : 

Way 1: 
 
 U can use default datasource properties in application yml and it will considered as primary automatically. and u can use simple @autowired jdbctemplate for first db.
 And u can add secondary datasource properties in application yml, and add custom datasource and inject the jdbctemplate bean and name that. get the second jdbctemplate by @qualifier annotation.
 
Way 2: 
 
 if ur not using default datasoruce properties then u need to add primary datasource properties add custom datasource and inject the jdbctemplate bean and should add @primary annotaion and name that and it will considered as primary. and u can use @autowired and qualifier with that name jdbctemplate for first db.
 And u can add secondary datasource properties in application yml, and add custom datasource and inject the jdbctemplate bean and name that. get the second jdbctemplate by @qualifier annotation.


callablestat=conn.prepareCall("CALL sys.SAMPLE_PRODCEDURE (?,?)");
callablestat.setInt(1, id);
callablestat.registerOutParameter(2,Types.REF_CURSOR);
callablestat.execute();
rs=(ResultSet) callablestat.getObject(2);

Here second ? is the Cursors , so set the cursor as java cursor value and once the callablestat executed get the cursor and cast as resultset.

getting rows/values types in while loop : 

while(rs.next()) --> resultset

while(rs.hasnext()) --> iterator

while(rs.hasmoreElements()) --> Vector and Enumeration.

And if ur creating the API's the API's should be different , if api/{id} and api is different. but api and api(@requestparm(id) int id) is same. So requestparam will not considered as different.

If one type of @bean is added or  @bean(name="sample") is added (any one) in config then u can get that bean by autowired directly no need to use qualifier annotaion.
If one type of bean added 2 times by @bean without (name="") then it will throw error. but it will work for only resttemplate, because resttemplate will register only one time in container.
So if one type of bean added 2 times u should mention the name for both and get this by @autowired and @qualifier , other wise any one of the bean u can mention it as @primary and u can get it one by only Autowired and other one by autowired and qualifier. but while doing 2 datasource any one of the bean should be primary.


Redis Cache : 

Redis Cache is used for load the api is very quickly from the cache if there is no change from the api response. 

To create the Redis cache u need to add the dependency spring-boot-starter-data-redis. And add @EnableCaching annotaion in ur appliaction.
And add the configuration code for JedisConnectionFactory, redis template and cachemanager also add the redis host properties in appliaction.yml.

For each api u will call some method in service . In that method u need to add @Cacheable and value name , key values. Ex: 	@Cacheable(value = "EMPLOYEE", key = "#e.getId() + '_' + #e.getName() + '_' + #e.getSalary()")
So for that api the cache will be set as Employee name under that all scenarios input. So if the same request hits again then it will be load from the redis cache and in the redis cache method calling exception u can call the same method with cachable to avoid the difficulties.
The Cachable should be declared in the method level.

To clear the redis cache u can mention the method @CacheEvict(value="EMPLOYEE",allEntries=true) to delete. For each api cache u need to create the sepeate method and to call . Its best to get the query parm in one api and based on the cache name u can call this method to clear which api cache to clear.  

For scheduled cache clear u can schedle for 24hr to call this clear cache method.

For get data from redis db, by using redis template u can have multiple opertaions based on ur key return type. So know ur key return type and use the operations accordingly.

OAUTH2: 

OAuth 2 is an authorization framework that enables applications to obtain limited access to user accounts on an HTTP service, such as Facebook, GitHub, and DigitalOcean. ... OAuth 2 provides authorization flows for web and desktop applications, and mobile devices.

If i am having the basic auth in my application , that can be hacked easily and there is no token concept, client need to convert as base64 code my credentials or directly pass the creditentials and call the api , so not much security in this case. To overcome these issues OAUTH2 came.

OAuth2 is a token-based security authentication and authorization framework.

In OAUTH2 there is 2 main components : 
 1. Authentication server : 
				* This server is used to create the tokens based on the username and password which is stored in the application. 
				* To create this Authentication server u need to add OAUTH2 dependency and web , to avoid the difficulites take raghavan sample auth program dependency.
				* U should mention the @EnableAuthorizationServer to make this Auth server. 
				* U Should configure the Authconfig class and mention the properties. In that configure ClientDetailsServiceConfigurer details shoulbe there like clientid , secret , scope , granttype . U can store multiple client id and all. This can be stored in in-memory or JDBC based. Since its a small data u can store in in-memory .
				                * ClientID and Secret means its basic secrity for ur auth service.
								* Scope means read , write, guest, admin like that
								* Grant type can have refresh_token , password , client_credentials and if ur using Grant type as password then u should configure AuthenticationManagerBuilder as well. this means ur using username , password like form login concept . If ur using grant type as client_credentials that means there is no user name and pass word login concept and just for security ur uasing that auth server.
				* Then u need to configure the username and password for formlogin to verify . that can be done by WebSecurityConfigurerAdapter class extends. So that username and passwords can be stored in DB or inmemory same like client creditentials. ex (https://blog.marcosbarbero.com/oauth2-centralized-authorization-opaque-jdbc-spring-boot2/)				 
				* Then the main point is about token store , As u know OAUTH is token based so once token is generated for the username and pwd which ur giving u will validate with the same Auth server so it should store these tokens somewhere . Thats below 3 types 
								* Inmemory token store (It will store the token in inmemory)
								* JDBCtoken store (It will store the tokens in JDBC)
								* (Preferred) JWT token store store encodes all the data about the grant into the token itself (so no back end store at all which is a significant advantage).  
								for reference (https://projects.spring.io/spring-security-oauth/docs/oauth2.html) 	
				* U can add some controller and api to verify . Also u can add @EnableResourceServer to ur Auth server to To Protect the service 
				* Once u have created Auth server the default endpoints are available  
								* /oauth/token --> To get the token . For this u need to pass the client id , client secret , scope, granttype , if grant type is password then u should add username and password. if grant type us client_credentials no need to add.
								* /oauth/authorize --> the authorization endpoint, if grant type is authcode then it will use.
								* /oauth/userinfo --> to check the token is valid or not and give the user details
								* oauth/check_token --> sometimes called the introspection endpoint, likely requires some kind of client authentication, either Basic or Bearer. 
								
 2. Resource server 
			
			    * This server is used to verify the token which u get from the Authentication server. So all micro services should act as the Resourceserver, then only it can validate the token.
				* To create the Resource server u should add Auth and jwt dependencies follow raghavans notes
				* And Add @EnableResourceServer to make as resource server.If make any microservice as resource server then all the endpoint from microservice need to be cheked and verified from Authentication server then only it will go inside. And add resource conf to skip the validataion apis as well.
				* And Add verfication properties for Resource server. userInfoUri: ${AUTH_URL:http://localhost:7777}/auth/userinfo 
				* By default the Resourceserver template will contact the server. userInfoUri path to chech the token. 
				* So in this path u can add Auth default /oauth/userinfo or ur custom Auth api as well. Both will be verify the tokens given by Auth with username or password and client creditails as well.
				* So if u want to add username, password for some apis then client creditails for apis in same application, then u can use resource server to check the user name and password, and whitelist the clientcreditails api and pass diffrent header like Authentication_Token and manual verify with jwt token. if Both username and password and client_credentials are using the same client id and password then no uses the resource server will work for both but if its diffrent then resource server will work for username and password.
And if ur using any third party ulrs as auth server then u can get the userinfo uri for validation for resorce server.
For OAUTH2 its better to follow rags guide and samples


Spring Boot with unit and integration testing : 

Unit Test : Unit Testing is a one of the testing done by the developers to make sure individual unit or component functionalities are working fine.
To make unit test u need to add test dependency and u need to add the @RunWith(SpringRunner.class) or @RunWith(MockitoJUnitRunner.class) annotation . 
If u add @RunWith(MockitoJUnitRunner.class) in the header and if ur going to test the service methods then u need to @InjectMocks for that service and in that service if ur using resttemplate or jdbctemplate or any other service to make that as @Mock . 
If u add @RunWith(SpringRunner.class) in the header and if ur going to test the service methods then u need to @InjectMocks or @Autowired for that service and in that service if ur using resttemplate or jdbctemplate or any other service to make that as @Mock or @MockBean.  it will support both
So @RunWith(SpringRunner.class) and add @SpringBootTest is preferred and @Autowired for service , @MockBean for service components.
or u can add  @RunWith(SpringRunner.class) and @InjectMocks for service and @mockbean for service components no need to add @springboottest
For checking exceptions @Test(expected = ArithmeticException.class) use like this.
assertEquals to check the strings
To mock the response from particular method or resttemplate or jdbctemplate use the following :
 Mockito.when(resttemplate.exchange("http://localhost:9999/getreq1?name=hello", HttpMethod.GET, entity, String.class))
				.thenReturn(new ResponseEntity("Hello TestCase1", HttpStatus.OK));
@Before is used to load the codes before running test cases.

To run the unit test case for the controllers and api follow below : 
@WebMvcTest(TestController.class) is used to test the controller. and mention the controller name .
@Autowired MockMvc mockMvc;	to call the controller.
should @MockBean TestService service; to mock.
To call the api in unit test case : 
mockMvc.perform(get("/get?name=sunil").contentType(MediaType.APPLICATION_JSON)).andExpect(status().isOk())
				.andDo(print()).andExpect(jsonPath("name", is("sunil")));

Integration test : 

We don’t need to mock anything because we want to call the remote mangas API.
We should use and mention the application class name @SpringBootTest(classes = TestCasesApplication.class, webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Autowired private MockMvc mvc;
and no need to mock and call the api as like unit test.

For reference in api with unit and integration testing  : https://www.baeldung.com/oauth-api-testing-with-spring-mvc

Create SOAP service in Spring boot : 

First u need to create a XSD file for based on ur request and response fields. Then add plugin to generate the java code from XSD and add web-service dependency. 
then add @Endpoint class to mention the operations and request and response. but this endpoint class should not be in the same package of XSD generated class package. and in the endpoint class should mention the namespace same as XSD.
U need to add service config beans in configuration, in that u need to mention the Bean name thats is the wsdl and add end uri. 

Consume SOAP service in spring boot :

We have 2 approaches to consume : 
 1 : Place the wsdl file in resource wsdl folder and  u need to add the plugin to convert wsdl to generate the java classes .
	 Add web-services dependency
	 Add Jaxb2Marshaller bean in configurations. 
	 Get the webservice template and call the end url of wsdl and request. Get the operation response . So based on the env u can  change the end uri of soap.

 2 : This appraoch is used for medimpact. 
	 place the wsdl file in any folder in the application and use the wsimport command to generate the code ( wsimport -s src/main/java -d src/main/java C:/Users/sunilkumar_m/Pictures/SPRINGBOOTPROJECTS/SoapClient/src/main/resources/wsdl/students.wsdl)
	 Then it will generate the webserviceclient classes and webservice interface . So create an object for webservice client and using that get the webservice object . So it will call the operations . U can send the request and u will get the response. 
	 So here u need to send the wsdl location for webservice client objects . U need to create the multiple wsdl files based on the envs . and mention the end uri in the corresponding wsdl based on the env.

Spring Batch : 

Batch processing is a processing mode which involves execution of series of automated complex jobs without user interaction. A batch process handles bulk data and runs for a long time.

Several Enterprise applications require to process huge data to perform operations involving −

Time-based events such as periodic calculations.

Periodic applications that are processed repetitively over large datasets.

Applications that deals with processing and validation of the data available in a transactional manner.

Architecture : Job Repository -> Job Launcher -> Job -> Step -> Reader , Processor , Writer 

U need to add the dependencies for batch and jdbc , mysql , web .

Add @EnableBatchProcessing annotaion in the application ,when u run the appilcation it will call the job and run the steps.

So the flow will be from @EnableBatchProcessing will call the job bean and in the job bean u can add multiple steps. Each step can have reader ,processor , writer . So based on the requirement u can mention the reader configurations and writer configurations.

Ex : CSV to MYSQL means the reader will read the data from csv file will send to the mapper class and it will convert to the list of pojo class objects and it will send to the processor. So each record is processed and return to the list of processed objects and it will send to the writer and writer will write the data to the destination.

U can schedule this process by scheduling and call joblauncher.run the jobs . And also u can add multiple steps in the job.  

ref :  https://walkingtechie.blogspot.com/2017/03/spring-batch-xml-file-to-csv-file.html , https://github.com/kishanjavatrainer/SpringBootBatchCvsToDb/blob/master/SpringBootBatchCvsToDb/src/main/java/com/infotech/batch/listener/JobCompletionNotificationListener.java, https://www.jackrutorial.com/2018/03/spring-boot-batch-read-from-mysql-database-and-write-into-a-csv-file-tutorial.html