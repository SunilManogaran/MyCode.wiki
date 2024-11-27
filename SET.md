SET : 

	No Methods : 
			
			Collections.sort
			Collections.Set
			Collections.get
			
To Update the values in the SET , need to copy from SET to LIST and use collections.set method then again copy to set.

hibernate 4.3.6. is version we are using 
Spring Framework 5.3.18
Spring boot -> 2.6.6

LinkedList and LinkedHshSet is used to maintain the insertion order . 

To find the largest String based on length : 

	1 ) To find the largest String in the arrag based on length we need to put it in treeMap <String.lenth, String value>, so it will sort the based on length.

		To get the final value of the treemap copy into list and get ..

	2 ) All the Strings will be in String array, and put those string length into linkedList , Use COllections.Max() method to find the max length of the list and find the index of the list with that max value , same as well in String array.
	
In String contains | symbol, if u want to split or replace shoud use \\| for those.

comparable interface is used to order the objects based on one field , need to overrite compareTo method
comparator interface is used to order the objects based on more than one field need to overrite compare method


constuctor is one time excucution, 
When the class instatanitae the variables will be initialize by constructor
but in setter methos after instatanite only we can intialize



the methos which return own class object -->Factory method

HashMap not synchronized , Hashtable and Concurrent HashMap Synchronized
ArrayList not synchronized , Vector Synchronized
StringBuilder not synchronized ,StringBuffer synchronized


Servlet :

RequestDispatcher =request.getrequestDispatcher
Servletconfig= getservletconfig
servletcontext=getservletcontext

JAVASCRIPT :

JS following BODMAS rule for additon .

IN JS --> "10" + 5 + 2 ==> 1052
          "10" + 5 * 2 ==> 1010
			"10" - 5 *2 ==> 0
			"10" / 2 ==> 5
			
			if other than "+" in the string it it will perform as the numeric actions.
			if "+" is thre it will considered as String and concat
			and also it will follow BODMAS rule
			if all the symbols are same other than BODMAS like ("10" + 5 + 2  or "10" - 5 - 2 ) it will traverse from left to right.
			
TOSCA --> Topology and Orchestration Specification for Cloud Applications		
We can make a constructor as private but only that class can create the object , we cannot use outside and cannot create the object outside.

Thre are 2 ways to restrict the class to inherit by subclass :

		1 ) Make a class as final.
		2 ) MAKE CONSTRUCTOR AS PRIVATE.
		
		
		
		
		
		
		
Singelton in JAVA:

The purpose of Singelton in java is used to control the object creation in the class by keeping the constructor as private.

ways to create the singelton : 
	1) Eagar initialication
	2) Static initialization
	3) Lazy initialization
	4) Thread safe initialization.






			
Dello:

a || b --> it will check atleast one condition for true;

a | b -->  it will both conditon even though if first condtion is true.

a && b --> it will check both conditions are true

a & b --> it will check second condition also even though first conditon is false same as a ^ b

a = 5 | 6 means, 5 value is 0101 , 6 value is 0110 . It will perform OR (addtion) operation and give the result as 0111 . so a= 7.

a = 5 & 6 means, 5 value is 0101 , 6 value is 0110 . It will perform AND (mutiplication) operation and give the result as 0100 . so a= 4.

a = 5 ^ 6 means, 5 value is 0101 , 6 value is 0110 . It will perform XOR (addtion and both sides are same 0 ) operation and give the result as 0011 . so a= 3.


Produce & consume :

wait and notify methods should be in syncronized block
wait to release the lock and paused the run.
notify is like resume the block.
inside run you cannot create the methods
in one run run block you can use many 6 block.
whenever the you mention it as wait method, that threadf will be paused and once you notified it will start where you stopped.and consider 2 synchronized block and first block your giving wait method, so it won't go to next syn block, it will pause that thread.
once ur using synchronized (), another thread cannot use that paramater.



Comparable & comparator is used to sort the List of class objects ;

Comparable needs to overwrite the Compareto method --> It will sort based on only one variable of Object.--(Collection.sort(list))

Comparator needsto overwrite the Compare method --> It will sort based on many variables of the object.-->(Collection.sort(list, Sortmethod class))

When comparing two object and collections contains method for objects we need to overwrite the hashcode and equals method.


To store the all sysouts from the program , 1 ) printstream o = new printstream(new File(input_filename))
											2 ) printstream out=system.out;
											3 ) System.setout(o);
											4 ) What are all the sysouts you want to store :
											5 ) System.setout(out);
											
											
Checked Exception :
Checked Exceptions are checked at compile time--> we will throws option for checked exception. but we can use try, catch also

Unchecked Exceptions are checked at runtime--> we can use try , catch , throws for this case.

when the exception occures in the program and unhandled the exception, first finally block will excecute

when the exception occures in the program and handled the exception, first catch block sentecnce then finally block will excecute

To create the Own Exception needs to extend the Exception class.


DynamicBinding Means Upcasting --> It means take the Super class object and assign to sub class; Note: Downcasting(Take the subclass object assign to super class) not possible 





Java Supports only call by value and it won't support call by reference.
we cannot copy the arrays like a=b; if we do both the variables will be point the same array. We need to use loop for copy the one array to another.


Whenever we are passing the arrays and Objects to other methods, we can change the values of array and Object. But in that method if the local objects/arrays has been created you can't assign and even if you assign there won't be any change in the array/objects.



We cannot remove the elements from the list/Arraylist while using or inside iterator loop. If your using it will throw the Failesafe exception.

If you want to remove the elements from list while using iteratror you should use CopyOnWriteArrayList in the case. 

REVISION JAVA:

To sort an array --> use Arrays.sort(a) method
Covert Arrays to String variable --> Arrays.toString(a) method willconvert all the array values to one string variable

if I am using stringbuffer.reverse(),  no need to assign another varable for reversed value.Its reversed itself.

There are 2 process to display current time 1 ) Calendar c=Calendar.getInstance(), c.getTime(). note : no need for Calendar c=new Calendar; directly go for Calendar.getInstance.
											2 ) Date d=new Date(); 
											
Format --> while convert the date to String
Parse --> While convert the String to Date


To convert char to int --> we need use int a=(int) char value then. int b=Character.getnumericvalue(a);
To convert int to char --> Char c=Character.forDigit(int variable, 10);
Collections.reverse()--> for reverse the list

To get locale in java Local lo=Local.getDefault();

To copy from one array to another array easy peocess is new array=firstarray.clone();

window.history.back()

In Map won't be duplicate keys;

To sort the list in reverse order --> Colection.sort(list, Collection.reverseorder());
To remove duplicate elements drom the list use the another SET and use addAll(oldlist);
To convert array to set to use arrays.aslist
To convert list to array to use listname.toArray(arayname)
Fatal error means invalid code problem with OS, illeagal instructions
To get a sub list from arraylist use arraylist.sublist(from, to)
TO create object by using new instance method, use Class.forname(class), and new instance 

HIBERNATE:


hibernate is framework , helps ORM , acts as persitance layer.


Dialect --> Dialect should be use while hibernet connect to DB, and Dialect tells to hibernate to use the appropiate SQL statements for choosen Database.

Inheritence Mapping : three ways to do inheritance mapping 1) Table per Hierarchy --> Useful and most wanted 
															2)Table per subclass
															3) Table per Concrete 
																
														Table per Hierarchy :
															
															Consider threee 3 classes each clases related to 3 different table. those three classes inherited each other. So, while setting the value for each table we need to set one column like descrimilator just for show the objects of the class to insert the table. this will mentioned in the hbm.xml file . its for created in the table to identify the class.

															
One to one :  1) first table normal column set as second table primary key (uni directional). So this time we need to set many-to-one in the first class hbm file mention the second class name and coulmn of 1st class .set unique is true. In the 2nd class hbm file one-one class name as first class name and prof-ref-

			2) first table primarykey column set as second table primary key (bi directional). So this time we need to set one-to-one in the first class hbm file mention the second class name and coulmn of 1st class .and constraint is true in the generatoe class.In the 2nd class hbm file one-one class name as first class name and prof-ref-

one to many : first table primary key column set as second table foreign key. So this time we need to set one-to-many in the first class hbm file mention the second class name and coulmn of 1st class . In the 2nd class hbm file many-one class name as first class name 



QUERYING : 

HQL ; use classes and properties instead of tables and columns
Criteria Query :
Native SQL query :

Concurrency : Cabability of database handle the multiple request from the hibernate.

Isolation is used to control the concurrency. if isolation is high concurrency will be low.

to set isolation hibernate.connection.isolation =2

Cache :
1st level --> mandatory , its related to freee the trips in thge DB . its related to session objects. all the operations done by session objects related to 1st level cahce. 	

2nd level cahche : optional, its related to sessionfactory objects , any operation can be done by the sessionfactory objects related to this cahce., to reduce entire apps cahce 

Lazy Loading : its used for performance management, its default lazy=true; it means it won't load the sub classes intially. and increase the performance. if you keep lazy=false , it will load all the classes initally, and decrease the performance. load() will follow this loading.

get() will follow eagar loading


NewtGlobal:

To sort two arrays and merge and remove duplicate elements --> add those two array in TreeSet.It will do all the same.
To find the same elements in two array	 --> convert those arrays into two list by using List=Arrays.asList(array); thes uses List1.retainAll(List2)
Big Omega notataion in data structure is used to find the A theoretical measure of the execution of an algorithm, usually the time or memory needed, given the problem size n, which is usually the number of items. Informally, saying some equation f(n) = O(g(n)) means it is less than some constant multiple of g(n). The notation is read, "f of n is big oh of g of n".

Diff b/w Soap and Rest --> SOAP doesnot support error handling but REST has built-in error handling. REST is lightweight and does not require XML parsing
Volatile --> Declaring a volatile Java variable means: The value of this variable will never be cached thread-locally: all reads and writes will go straight to "main memory"; Access to the variable acts as though it is enclosed in a synchronized block, synchronized on itself. 



AOP - Aspect programming language that complements OOPS and span the mutiple points in the program its called cross-cutting concern, that is used to seperate the program from the business logic.
before and after both are need to use JONTPOINT p, 
Around advice, need to return obj, and use Proceeding joint pont
After returning need to use both pointcut and returning=result in @Around, and use both JointPoint and Object b in the method.
After throwigng need to use both pointcut and throwing=error in the @After and use both jointpoitn and Throwable b in the method. 

In SPRING , A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at the startup.

@Resource and @Autowire both are doing the same function but @Resource work based on name and haivng name attribute.


Integer is a wrapper class it has static methods , we can use this for Object places.
int is used for arithmatic operation.


To find the common data b/w 2 arrays :

	Integer[] a={10,20,30,40};
	Integer[] b={10,20,50,80};
	
	List<Integer> li=Arrays.asList(a);
		List<Integer> li1=Arrays.asList(b);
	for(int i=0;i<li.size();i++){
		
		if(li1.contains(li.get(i))){
			System.out.println(li.get(i));
		}
		
		
	}
	
	
	
	To find the no. occurance :
	
			String c = "amazon";
		String[] asd = c.split("(?!^)");
		HashMap<String, Integer> hash = new HashMap<String, Integer>();
	
		for (int i = 0; i < asd.length; i++) {

			if (hash.containsKey(asd[i])) {

				hash.put(asd[i], hash.get(asd[i]) + 1);
			} else {
				hash.put(asd[i], 1);
			}

		}
		System.out.println(hash);
			
			
			
In Synchronized() block we should use no null object refernces linke list and object refe, don't use int and string values.


In SPRING : 
To conncet to database we have 4 approches :
 
	1. JDBCTemplate
	2. NamedparameterJDBCTemplate
	3. SimpleJDBCTemplate
	4. SimpleJdbcInsert and SimpleJdbcCall

1. JDBC TEMPLATE :
   For Insert, update, delete data from DB:
   
   In JDBC template we can insert,delete,update the data of DB by using normal approach --> first create the jdbctemplate and initialize in constructor , and create method for insert , update, delete. In those methods create the String for query and call the jdbctemplate.update(query). Like in the all methods.

   In JDBC template we can insert,delete,update the data of DB by using prepare statement approach --> first create the jdbctemplate and initialize in constructor , and create method for insert , update, delete. In those methods create the String for query with ? in the data places and call the jdbctemplate.execute(query, new Preparestatementcallup)() and overwrite the Doinpreparestatment method and apply the data with the ?. Like in the all methods.

   For Extract Data from DB :
   
   In JDBC template we have ResultSetExtractor and ROWMapper for Extract the data.
   
   In ResultseTExtractor we need implement and create the Srting for query and call the method Jdbctemplate.query(query,new ResultsetExtractor<LIST<emp>>) and overwrite the method extractdata() --> in ResultseTExtractor we need to pur the data in LIst and return the list.
	
	In RowMapper we need implement and create the Srting for query and call the method Jdbctemplate.query(query,new RowMapper<emp>) and overwrite the method Maprow() --> in RowMapper default it will put in collections so just we need to return the objects.

2.NamedparameterJDBCTemplate

	Here we will write the query with :name,:name1 like that and we will put the values in one map and we will do like preparestaement

3. SimpleJDBCTemplate 

	Here we will write the query with ?,?,? but direct call jdbctemplate.update(query,e.getname,e.getname1). No need to overwrite preparestatement method adn all. Just directly assign the values in the jdbctemplate.update(query,e.getname,e.getname1).


SPRING WITH HIBERNATE :

Steps: 

	1. Create the POJO class with variables which are going to map with  table
	2. Create the hbm.xml file for mapping with table
	3. Create the Application.xml , in the file first declare the basic data source with all details and declare the local sessionfactory add mapping resource and cfg details, then add that to hibernatetemplate then pass that to our class
	4. Create the class for declare the hibernatetemplate and methods for save , delete , update , loadall, get emp from DB.
	5. main class for call those methods.
	
Approaches to create the bean in Spring :
1. XML based
2. java based -->@Configuration, @Bean
3. Annotation based --> @Required, @Autowired, @Qualifier



Telephonic:

What is the key use of hibernate --> its a database independant.

types of joints in SQL :
A JOIN clause is used to combine rows from two or more tables, based on a related column between them.

Inner join 
left join
right join
full outer join
cross join

what is the use of group by operation in sql : This is an aggregate function such as the SUM, COUNT, MIN, MAX, or AVG functions. This is the column or expression that the aggregate_function will be used on.


Types of servlet : 

Gneric servlet
HTTP servlet


HTTP servlet methods:

doGet()
doPost()
doHead()
doPut()
doDelete()
doOptions()
doTrace()


inbulit jsp objects :

out	
request	
response	
session	
application	
exception	
page	
pageContext	
config

Using JDBC CallableStatements to Execute Stored Procedures : 

Connector/J exposes stored procedure functionality through JDBC's CallableStatement interface.

Connection.prepareCall().


SPRING MVC :

We cannot use html in the welcome-list file if your using Spring, we can use jsp in the Spring
Also we cannot use html in the form or intial clicnt thing.

Only HTML we can use in simple servlet or jsp application.

@RequestMapping (/path) --> map with the url
@ModelAttribute("emp") --> used to direclty map the values from form to emp object pojo class.
@Model --> used to set the attributes and objects,collections , instead of doing the request.setAtttribute, but it will work simple return String methods.


To convert Txt file to XML :

steps: 
Streamoutput --> o/p filename.
SAXTransformerfactory
TransformerHandler
Transformer and transformer.setproperties.
TransformerHandler.setresult(o/p);
AttributeExtn:
att.addattribute
TransformerHandler.startElement();--> element name, atts value
TransformerHandler.characters()-->element values.
TransformerHandler.endElement()


this approach is used to convert bul of txt file recs to xml.

For sample one object fields we can use JAXB, XSTRAM, CASTOR spring approaches.

Groupby function should not be in the select , it should be in the last 

select sum(case when marks>0 then marks else 0 end)  as positivenumber,  sum(case when marks<0 then marks else 0 end) as negativenumber from sun;

String.toCharArray cannot be Character[] c;



AutoBoxing:
Converting primitive datatypes to Wrapperclass automatically by the compiler

Unboxing :
Converting Wrapper class to Primitive data types

Call by Value: 
i am passing data or variable/Object to the method as paramater and in the method i am changing that parameter values or assigning new object to that parameter Object it will not affect the source object or source data or variable . its called call by value.

I am passing Object to the method as parameter and in the method i am changing the Object properties like OBJ.data=10, it will affect the source data or source varaible . that is y java will not support call by references. 

https://javapapers.com/core-java/java-pass-by-value-and-pass-by-reference/ 

If two objects are equal, they MUST have the same hash code.
If two objects have the same hash code, it doesn't mean that they are equal.
Overriding equals() alone will make your business fail with hashing data structures like: HashSet, HashMap, HashTable ... etc.
Overriding hashcode() alone doesn't force Java to ignore memory addresses when comparing two objects.
Default implementation of equals() class provided by java.lang.Object compares memory location and only return true if two reference variable are pointing to same memory location i.e. essentially they are same object.

Java recommends to override equals and hashCode method if equality is going to be defined by logical way or via some business logic

https://www.javaworld.com/article/3305792/learn-java/java-challengers-4-comparing-java-objects-with-equals-and-hashcode.html

without overwriting hash code and equals methods , if u compare 2 objects with equals method it will just compare the reference id and memory location and will return false.
if u overwrite only equals method it will check the object data's are eqals and we can coustomize the data details in equals method.
for hash set , hash map, hash table while adding the object it will calculate the hashcode for bucket and put the object into that bucket. So before adding next object we need to get the hashcode for avoid the duplicate object to add.
if we object hashcodes are same then it will call equals method compare that object values if it is same it will ignore. if it is diff it will add it does not meean if hash codes are same objects are same.

https://howtodoinjava.com/java/basics/java-hashcode-equals-methods/

https://stackoverflow.com/questions/6493605/how-does-a-java-hashmap-handle-different-objects-with-the-same-hash-code


equals and ==;

equals method only check the content , whether we create from new key word or literal . 
when we create the String by using new keyword , it will create the object in heap memory first then it will point to String constant pool. 
== method will check the objects are pointing to same memory location. 

		String a="test";
		String b="test";
		String c=new String("test");	
		String d=new String("test");
		
		
		System.out.println(a == b); ---> true (both are pointng to same memory location in String constant pool)
		System.out.println(a == c); ---> false (because a is pointing to String contant pool but c is pointing to heap memory )
		System.out.println(c == d); ---> false (because c is pointing to one memory in heap , d is pointing to another memory in heap, but both different reference from heap memory will point to same memory in String constant pool. So == will get differnce memory location for thes objects because of heap memory so its false)
		c=c.intern(); (it will convert  this object directly point to String constant pool memory location instead of first point to heap memory)
		System.out.println(a == c); --> true (now both are pointng to same memory location in String constant pool)
		System.out.println(c == d); --> false (because c is pointing to String contant pool but d is pointing to heap memory )
		
		
  String str5 = String.format("%-10s", "4090").replace(' ','0'); // 4090000000
  String str5 = String.format("%10s", "4090").replace(' ','0'); // 0000004090
  System.out.println(Pattern.matches("[a-zA-Z]{4}", "a1un"));//false
  
  Which exception should be declared
Ans) checked exception only, because:

unchecked Exception: under your control so correct your code.
error: beyond your control e.g. you are unable to do anything if there occurs VirtualMachineError or StackOverflowError.

java.io 

Serializations cannot do for static variables , static values will be shared to the all objects, transient values cannot be shared and default values will come.

In simple words a static synchronized method will lock the class instead of the object, and it will lock the class because the keyword static means: "class instead of instance".

The keyword synchronized means that only one thread can access the method at a time.
And static synchronized mean:

Only one thread can access the class at one time.


JDBC via JAVA : 
1) Register driver class
2) Create connection
3) Create statement
4) excecute query
5) close connection



The web container maintains the life cycle of a servlet instance. Let's see the life cycle of the servlet:

Servlet class is loaded.
Servlet instance is created.
init method is invoked.
service method is invoked.
destroy method is invoked.


In java, String concatenation is implemented through the StringBuilder (or StringBuffer) class and its append method. String concatenation operator produces a new string by appending the second operand onto the end of the first operand. 

There is no default value for local variable

Aggregation is weak Association while composition being a strong one


In try block having 10 lines of code , if 5th line having exception it will go to either catch or finally but in try block remaining 5 lines will not run , after the finally or catch block codes will execute.

Collections is an utility class present in java.util. package to define several utility method (like sorting,searching ) for collection object. Collections is a class which has some static methods and that method returns the collection. Collection is an interface,rather than root interface in collection hierarchy.

Window is the object of browser, it is not the object of javascript. The javascript objects are string, array, date etc.

<meta name="viewport" content="width=device-width, initial-scale=1.0"/>   --> HTML for device view

<meta name="viewport" content="width=device-width, initial-scale=1.0">   --> for Imag also

By using the HTML <picture> element, you can set two or more imagesaccording to the browser width. It will change the picture when you change the browser-size. i.e. desktop and phone.

In Oracle Varchar2 in Mysql varchar

save:

will return the id/identifier when the object is saved to the database.
will also save when the object is tried to do the same by opening a new session after it is detached.

Persist:

will return void when the object is saved to the database.
will throw PersistentObjectException when tried to save the detached object through a new session.

native is  used whenever you have your underlying database handling the primary key generation. Hibernate choose itself a best way to generate id according to database it is interacting with

whenever you are confused which generator to choose, give a try with native.

use assigned whenever you have own style of generating ids. Sometimes whenever i've random data in my table and hibernate is unable to identify pattern for generating next id, i use assigned so that i can manually generate my ids and supply it  for persistence.

Remember, if you haven't chosen any generator you have supply it by yourself i.e. assigned is a default generator.


Table per Hierarchy --> discriminator column , single table 
Table per concreate --> union sub class , table per class, duplicate columns 
Table per Subclass  --> join sub class, table per class, no duplicate coulmns and primary key , foreign key relationship

List and Map index based in Hibernet, bag and set doesn't require index.
Cascade = "all" means to apply all primary cascade types. As of Hibernate 5.3, these types are:

"delete" / "remove",
"detach" / "evict",
"merge",
"lock",
"persist",
"refresh",
"replicate",
"save_update" / "update"


for(Map.entry m: map.entrySet())

A primary key is a field in a table which uniquely identifies each row/record in a database table. Primary keys must contain unique values. A primary key column cannot have NULL values. A table can have only one primary key, which may consist of single or multiple fields.

Many to Many -https://dzone.com/tutorials/java/hibernate/hibernate-example/hibernate-mapping-many-to-many-1.html

One to Many --> One qn have many answers 
Many to Many --> each student have many classes and each class belongs to many students || each employee have many projects and Each project have many employees.
One to One --> One employee have only one Address.
Many to One --> Many employees have only one office address 


To use lazy collection, you may optionally use lazy="true" attribute in your collection. It is by default true, so you don't need to do this. If you set it to false, all the child objects will be loaded initially which will decrease performance in case of big data.

HQL
HCQL
NamedQuery --> preferred 

Although cookies and cache are two ways to store data on client's machine, but there are difference between cache and cookies and they serve different purposes. Cookie is used to store information to track different characteristics related to user, while cache is used to make the loading of web pages faster.Fc
Hibernate caching improves the performance of the application by pooling the object in the cache. It is useful when we have to fetch the same data multiple times

First Level Cache
Session object holds the first level cache data. It is enabled by default. The first level cache data will not be available to entire application. An application can use many session object.

Second Level Cache
SessionFactory object holds the second level cache data. The data stored in the second level cache will be available to entire application. But we need to enable it explicitely.

EH Cache
OS Cache
Swarm Cache
JBoss Cache



Spring : 

JDBCTemplate.Update (Query) 
JDBCTemplate.Update (Query, new Object(parms)) - for preparestatement 

JDBCTemplate.execute(Query);
JDBCTemplate.execute(String sql,PreparedStatementCallback<T>);  

JDBCTemplate.query(Query, new Object(parms)) - for preparestatement 

JDBCTemplate.query for select query ,update for update the DB, excute is used for update

To Call the stored procedure by JDBCtemplate : 



To fetch data from DB by using JDBC Template :

jdbcTemplate.call(new CallableStatementCreator() {

} 

or in the query use "CALL stored procedure name" and use the query with jdbcTemplate.update(query,new object) as like preparestatement;
 1) ResultSetExtractor: 
            JDBCTemplate.query(query,new ResultsetExtractor <<List<POJO class>>>){
			  public List<Employee> extractData(ResultSet rs) throws SQLException,  
            DataAccessException { }
			}


 2) Row Mapper : 
			RowMapper saves a lot of code becuase it internally adds the data of ResultSet into the collection.

			emplate.query("select * from employee",new RowMapper<Employee>(){  
    @Override  
    public Employee mapRow(ResultSet rs, int rownumber) throws SQLException {  
        Employee e=new Employee(); 
		
		
		
Model - A model contains the data of the application. A data can be a single object or a collection of objects.
Controller - A controller contains the business logic of an application. Here, the @Controller annotation is used to mark the class as the controller.
View - A view represents the provided information in a particular format. Generally, JSP+JSTL is used to create a view page. Although spring also supports other view technologies such as Apache Velocity, Thymeleaf and FreeMarker.
Front Controller - In Spring Web MVC, the DispatcherServlet class works as the front controller. It is responsible to manage the flow of the Spring MVC application.

The context:component-scan element defines the base-package where DispatcherServlet will search the controller class.

@RequestMapping(value="",method=REQUESTMETHOD.POST)


If your calling post/get method api , u can directly bind the values by path key word and in the method u need to use @ModelAttribute that object which needs to bind.


If ur using any class inside that @Autowired, then u need to create Object for that class also by autowired . If ur creating by new keyword then it will call some methods which is not using Autowired values but will not work autowired values using methods.

Convert POJO class to XML : 

JAXB --> we can map the pojo class which needs to be convert as xml and create object for JAXBContext and call marshell method.
XSTREAM --> no need to map , just u need to mention the pojo class name. it will map default. create object for JAXBContext and call marshell method.
CASTOR --> need to create mapping file and mention the pojo class name. create object for JAXBContext and call marshell method.


Convert XML FILE to POJO : 

JAXB --> need to call the xml file by using FILE f=new file(sample.xml),create pojo class which needs to get the values from XML file then create object for JAXBContext and call unmarshell method.


We cannot declare the top class / single class as private but we can make inner class as private.

To avoid inheritance for the class we need make the class as final or give private constructor

The init-method attribute specifies a method that is to be called on the bean immediately upon instantiation. Similarly, destroymethod specifies a method that is called just before a bean is removed from the container.

@Autowired annotation used with setter methods, it tries to perform byType autowiring on the method.



Anotations in Spring : 

@Required - > will convert the optional setter injection to mandatory
@Autowired - > will convert the by type autowired
@Qualifier - > Will use alog with @Autowired and we can create the multiple beans and by using using qualifier we can identify which bean needs to injection
@Postintiation - > init method
@Predestory - > destory method
@Resource -> Auto wired by name


Logger log = Logger.getLogger(MainApp.class.getName());


Model and ModelAndView will keep the attributes values through out the application.

@ModelAttribute and @RequestBody both are same will bind the values from form to object and keep while comes to requesting the url. but requestbody will take values in JSON and ModelA will take as key value pair.


Authentication means confirming your own identity, while authorization means granting access to the system. In simple terms, authentication is the process of verifying who you are, while authorization is the process of verifying what you have access to.


Authentication auth = SecurityContextHolder.getContext().getAuthentication();  



SPRING-BOOT / WHY SPRING BOOT / WHAT IS THE ADANTAGE OF MICRO SERVICES/ SPRING BOOT  :

Spring boot is the Rapid application development of spring framework. Its the advanced the version of spring framework. its used to develop the web applications. 

It has built-in Tomcat, Jetty or Undertow directly. You don't need to deploy WAR files.

Create stand-alone Spring applications that can be started using java -jar.

It automatically configure Spring whenever possible.

It provides production-ready features such as metrics, health checks and externalized configuration.

Absolutely no code generation and no requirement for XML configuration.

Spring Boot does not generate code and there is absolutely no requirement for XML configuration.it decrease the effort of developer.
 

WHAT IS MICRO SERVICES : 

Micro Service is an architecture that allows the developers to develop and deploy services independently. Each service running has its own process and this achieves the lightweight model to support business applications.


WHAT IS MONOLETHIC : 

Monolithic Architecture. Monolith means composed all in one piece. The Monolithic application describes a single-tiered software application in which different components combined into a single program from a single platform.

WHAT IS DIFFERENT B/W MONOLETHIC AND MICRO SERVICES : 

See Raghavan's doc reference 

SPRING BOOT / MICRO SERVICES ARCHITECTURE : 
 
         COMPONENTS IN MICRO SERVICES ARCHITECTURE :
							
					1. ZUUL Gateway Service : 
							
							* This is the first entry point of micro service architecture and from UI. 
							* Its used for Proxy the services. 
							* Its used to loadbalance the services.
							* @EnableZuulProxy to create the ZUUL Gateway service
							* There is pre and post processor features in gatway services to before and after service.
							* Its should be register with the same ureka discovery server which is going to by pass with the service ID.
							
					2. Eruka Discovery Service : 
							
							* This service is used to register the all micro services in cloud.
							* All the microservices in the cluster register themselves to this server.
							* When making a REST call to another service, instead of providing a hostname and port, they just provide the service name.
							* To make the Eruka Discovery server @EnableEurekaServer and configure some properties.
							* To Register with this Eruka server @Configuration with either @EnableDiscoveryClient or @EnableEurekaClient – note that this annotation is optional if we have the spring-cloud-starter-netflix-eureka-client dependency on the classpath.
							* This service provide the all application info , node details , herat beat details, weight to the ZUUL gateway service .	
					3. Config Service :
					
							* pattern where the configuration for all services is managed in a central repository rather than being scattered across individual services.
							* Each service pulls its configuration from the central repository on startup.
							* To make Config server @EnableConfigServer with some configuration properties for get git details.
							* Add the org.springframework.cloud:spring-cloud-starter-config dependency in order to connect to the Config Server.
							* Add the config server details in the bootstrap.yml file. Because when your micro service is connect to spring cloud those details should be added in bootstrap.yml file. And this file will load before application yml file.
							* If your config server is registered with discovery , You can directly consume the config server by discovery with service name.
							* So once configured ,Our micro service configuration flow will be 1) configuration server application yml based on dev or qa which profile we are running 2) microservice-dev.or qa .yml file in configuration server 3) Microservice local.yml by default 
					4. Swagger Documentation :
							
							* @EnableSwagger2 is used to do the documentation of our micro services to test the api in browser. 
							* Also We can overwrite the swagger methods to consume many features.
							* In Gateway Service we add the links to all micro service swagger to one api.
					
					5. Maintenance Service (Spring Boot Admin Service) :
					
							* @EnableAdminServer is used to make the admin server, Its needs to be register with discovery So it will show the all micro service staus and details in UI which are all registerd in same discovery service.
							* Also it can send an email for the particular user which is down and up.
 
 
 
 
	Process of Micro Service : 
	
		* First create the Eureka Discovery Server.
		* Create the Config Server and Register with Discovery .
		* Create the Gateway Service and Register with Discovery.
		* Create the Admin Service and Register with Discovery.
		* Create the Micro Service and Connect to Config Service and Register with Discovery if u want Oauth2 configure.
 
 Register Ureka (discovery)
 Connect Config Service
 Enable OAuth2
 Enable Swagger Documentation
 Create Discovery service 
 Create Gateway Service 
 Create Config Service
  
 
SPRING BOOT BASICS : 

@RestController is a stereotype annotation. It adds @Controller and @ResponseBody annotations to the class.

@RequestMapping(value = "/hello", method = "GET") 

spring.application.name -> application name, it can be used as service ID in discovery

server.port -> set the port number for the application

To get production-ready features, we should use spring-boot-actuator module.

Thymeleaf
It is a server side Java template engine for web application. It's main goal is to bring elegant natural templates to your web application.

In Spring Boot, everything is auto configured; no manual configurations are needed

The entry point of the spring boot application is the class contains @SpringBootApplication annotation and the main method.

@SpringBootApplication annotation includes Auto- Configuration, Component Scan, and Spring Boot Configuration.

If you added @SpringBootApplication annotation to the class, you do not need to add the @EnableAutoConfiguration, @ComponentScan and @SpringBootConfiguration annotation. The @SpringBootApplication annotation includes all other annotations.

We should specify the version number for Spring Boot Parent Starter dependency. Then for other starter dependencies, we do not need to specify the Spring Boot version number

Application Runner and Command Line Runner interfaces lets you to execute the code after the Spring Boot application is started.

@Value annotation is used to read the environment or application property value in Java code.@Value("${property_key_name}")

Logging configuration details are configured in logback.xml file. The logback.xml file should be placed under the classpath.

Building Rest API in SpringBoot : 

@RestController is a stereotype annotation. It adds @Controller and @ResponseBody annotations to the class.

@RequestMapping(value = "/hello", method = "GET") --> Default method will be GET

In the RequestMapping Method we need to return the ResponseEntity<Object> , because it will convert our response into JSON with custom staus code.

Request input types --> No request parm, @RequestBody --> it will bind the request body into the model class which we mentioned in the method, GET wil not have the Requestbody , @PathVariable("id") String id) --> it we can use for both all method types like GET,POST,PUT ,DELETE. while mention the request mapping we need to put the path variable names so it will use. ( @RequestMapping(value = "/products/{id}", method = RequestMethod.PUT)
   public ResponseEntity<Object> updateProduct(@PathVariable("id") String id, @RequestBody Product product) { 
   ), @RequestParam(value = "name", required = false, defaultValue = "honey") String name) --> it we will use in the api with ? and pass the values to the parms. 
   
   We can use both pathparms and @requestbodytogether for an API. 
   
@ControllerAdvice is an annotation, to handle the exceptions globally.   
@ExceptionHandler is an annotation used to handle the specific exceptions and sending the custom responses to the client.

You can use the Interceptor in Spring Boot to perform operations under the following situations −

Before sending the request to the controller

Before sending the response to the client

In Interceptor we will override preHandle() ,postHandle(),afterCompletion() methods

A filter is an object used to intercept the HTTP requests and responses of your application. By using filter, we can perform two operations at two instances −

Before sending the request to the controller
Before sending a response to the client.

In filter we will override destroy() ,doFilter , init methods

If the server.port number is 0 while starting the Spring Boot application, Tomcat uses the random port number.


Swagger2 is an open source project used to generate the REST API documents for RESTful web services. It provides a user interface to access our RESTful web services via the web browser.

Hystrix is a library from Netflix. Hystrix isolates the points of access between the services, stops cascading failures across them and provides the fallback options.
For example, when you are calling a 3rd party application, it takes more time to send the response. So at that time, the control goes to the fallback method and returns the custom response to your application.


REST TEMPLATE : 

You will have to follow the given points to consume the API −

Autowired the Rest Template Object.
Use HttpHeaders to set the Request Headers.
Use HttpEntity to wrap the request object.
Provide the URL, HttpMethod, and Return type for Exchange() method.


HttpHeaders : its used to set the headers like authorization and content type as JSON or XMLformencoded .
 For Authorization you can send the bearer token if its a basic user name and pwd then u need to convert as a base64 token then set.
HttpEntity : Its used to bind the request body and headers together. 
so u need to mention the requestbody model name in the http entity . 
if its get url u can put string or pass empty httpentity . 
If incase u need to pass list to the api then u can mention the List as the requestbody type or try template.postforobject method.
another scenario is if the api is urlencoded u cannot pass the model class or JSON that case u need pass multiplemap .In normal case also u can pass multimap.
ResponseEntity : Its used to get the response from the resttemplate ,
 in the responseentity u need to mention the response model . 
 by default resttemplate will return hashmap .
 U can use string also but need to convert as JSON. 
 If from the rest template.exchange().getbody can assign to directly response model.

if there is no authorization , no need to pass headers to the httpentity.


All the rest api methods needs to return responseentity<Object> , u can customize with ur own response and status.


Get Without Token: 

HttpHeaders headers = new HttpHeaders();
HttpEntity<String> request = new HttpEntity<String>(headers);
ResponseEntity<HashMap> response = cmsRestTemplate.exchange(colorsApi+color, HttpMethod.GET, request, HashMap.class);
response.getBody();

Get with Token : 

HttpHeaders headers = new HttpHeaders();
String bearer = "Bearer " + accessToken;
headers.set("Authorization", bearer);
HttpEntity<Object> entity = new HttpEntity<>(headers);
ResponseEntity<CardsOnFileResponse> cardfileresp = null;
cardfileresp	= oktaRestTemplate.exchange(cardOnFile, HttpMethod.GET,
entity, CardsOnFileResponse.class);
cardfileresp .getbody();

POST without token: 

HttpEntity<configurationsRequest> configurationsRequestEntity;
configurationsRequestEntity = new HttpEntity<>(configurationsrequest);
ResponseEntity<ConfigurationsResponse> configurationsresponse = null;
configurationsresponse	= cmsRestTemplate.exchange(configurationsApi, HttpMethod.POST,
configurationsRequestEntity, ConfigurationsResponse.class);
configurationsresponse .getbody();


POST WITH TOKEN: 
HttpHeaders headers = new HttpHeaders();
String bearer = "Bearer " + accessToken;
headers.set("Authorization", bearer);
HttpEntity<configurationsRequest> configurationsRequestEntity;
configurationsRequestEntity = new HttpEntity<>(configurationsrequest,headers);
ResponseEntity<ConfigurationsResponse> configurationsresponse = null;
configurationsresponse	= cmsRestTemplate.exchange(configurationsApi, HttpMethod.POST,
configurationsRequestEntity, ConfigurationsResponse.class);
configurationsresponse .getbody();


GET WITH RETURN LIST FROM API : 

ParameterizedTypeReference<List<Suggestion>> responseType = new ParameterizedTypeReference<List<Suggestion>>() {
};
RequestEntity<String> entity = null;
ResponseEntity<List<Suggestion>> suggestionResponse = drugServiceRestTemplate
.exchange(baseUrl + "lookup?prefixText={prefix}&count={count}&otc={otc}", 
HttpMethod.GET, entity, responseType, prefix, count, false);

POST WITH RETURN LIST FROM API: 

ParameterizedTypeReference<List<Suggestion>> responseType = new ParameterizedTypeReference<List<Suggestion>>() {
};
HttpHeaders headers = new HttpHeaders();
String bearer = "Bearer " + accessToken;
headers.set("Authorization", bearer);
HttpEntity<configurationsRequest> configurationsRequestEntity;
configurationsRequestEntity = new HttpEntity<>(configurationsrequest,headers);
ResponseEntity<List<Suggestion>> suggestionResponse = drugServiceRestTemplate
.exchange(baseUrl + "lookup?prefixText={prefix}&count={count}&otc={otc}", 
HttpMethod.POST,  configurationsRequestEntity  , responseType, prefix, count, false);


POST WITH CONTENTTYPE AS URLENCODED AND USE OF MULTIMAP : 

HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
MultiValueMap<String, Object> map = new LinkedMultiValueMap<String, Object>();
HttpEntity<MultiValueMap<String, Object>> request = new HttpEntity<MultiValueMap<String, Object>>(map, headers);
map.add("MerchantGuid", accessTokenRequest.getMerchantGuid());
map.add("SessionRequestType", String.valueOf(accessTokenRequest.getSessionRequestType()));
map.add("Signature", accessTokenRequest.getSignature());
map.add("MerchantDevelopmentEnvironment", accessTokenRequest.getMerchantDevelopmentEnvironment());
map.add("Packet", accessTokenRequest.getPacket());

ResponseEntity<String> accessTokenResponse = oktaRestTemplate.postForEntity(accessTokenUrl, request,
String.class);
org.json.JSONObject soapDatainJsonObject = XML.toJSONObject(accessTokenResponse.getBody());
System.out.println("map response:" + toMap(soapDatainJsonObject));
return toMap(soapDatainJsonObject);

PASS BASE 64 TOKEN with security dependency (type 1): 
we need to add spring-boot-starter-security dependency and security.basic.enabled=false in application yml
String plainCreds = username + ":" + password;
byte[] plainCredsBytes = plainCreds.getBytes();
byte[] base64CredsBytes = Base64.encode(plainCredsBytes);
String base64Creds = new String(base64CredsBytes);

HttpHeaders headers = new HttpHeaders();
headers.add("Authorization", "Basic " + base64Creds);

HttpEntity<String> request = new HttpEntity<String>(headers);
 ResponseEntity<LiferaywebimagesModel> response1 = rt.exchange(uri, HttpMethod.GET, request,
LiferaywebimagesModel.class);
LiferaywebimagesModel ll = response1.getBody();

PASS BASE 64 TOKEN (type 2): 

import org.apache.tomcat.util.codec.binary.Base64;

	HttpHeaders headers=new HttpHeaders();
		headers.setContentType(MediaType.APPLICATION_JSON);
		String uri="http://localhost:8080/getreq?name=sample";
		String plainCreds = "jduser" + ":" + "jdu@123";
	//	byte[] plainCredsBytes = plainCreds.getBytes();
	//	byte[] base64CredsBytes = Base64.encode(plainCredsBytes);
	// String base64Creds = new String(base64CredsBytes);
	
	String base64Creds = new String(Base64.encodeBase64(plainCreds.getBytes()));
	
	//	HttpHeaders headers = new HttpHeaders();
		headers.add("Authorization", "Basic " + base64Creds);
		HttpEntity<String> entity=new HttpEntity<>(headers);
		
		System.out.println(uri);
		try{
		ResponseEntity<String> reponse=resttemplate.exchange("http://localhost:8080/getuser", HttpMethod.GET, entity, String.class);
		return reponse.getBody();
		}catch(Exception e){
			e.printStackTrace();
			return null;
		}
	

	

One Way of PASS LIST to API : 

List<Employee> newEmployees = new ArrayList<>();
newEmployees.add(new Employee(3, "Intern"));
newEmployees.add(new Employee(4, "CEO"));
 
restTemplate.postForObject(
  "http://localhost:8080/employees/",
  newEmployees,
  ResponseEntity.class);
  
  
another Way of PASS LIST to API : 

	};
		HttpHeaders headers=new HttpHeaders();
		headers.setContentType(MediaType.APPLICATION_JSON);
		String uri="http://localhost:8080/getreq?name=sample";
		String plainCreds = "user" + ":" + "pwd";
	//	byte[] plainCredsBytes = plainCreds.getBytes();
	//	byte[] base64CredsBytes = Base64.encode(plainCredsBytes);
	// String base64Creds = new String(base64CredsBytes);
	List<SampleModel> li =new LinkedList<>();
	SampleModel ss=new SampleModel();
	ss.setAge("25");
	ss.setName("sunil");
	
	SampleModel ss1=new SampleModel();
	ss1.setAge("35");
	ss1.setName("sunil1111");
	
	li.add(ss);
	li.add(ss1);
	
	String base64Creds = new String(Base64.encodeBase64(plainCreds.getBytes()));
	
	//	HttpHeaders headers = new HttpHeaders();
		headers.add("Authorization", "Basic " + base64Creds);
		HttpEntity<List<SampleModel>> entity=new HttpEntity<>(li,headers);
		
		System.out.println(uri);
		try{
		ResponseEntity<List<SampleModel>> reponse=resttemplate.exchange("http://localhost:9999/post4", HttpMethod.POST, entity, type);
		return reponse.getBody();
		}catch(Exception e){
			e.printStackTrace();
			return null;
		}
	

List<Employee> newEmployees = new ArrayList<>();
newEmployees.add(new Employee(3, "Intern"));
newEmployees.add(new Employee(4, "CEO"));
 
restTemplate.postForObject(
  "http://localhost:8080/employees/",
  newEmployees,
  ResponseEntity.class);
  
OAUTH2 : 

Types of tokens : Inmemory token, JDBCtoken, JWTtoken

when your using Inmemory token --> you need to mention @enablewebsecurity, and overwrite Configure method for mention user name and pwd. Its a basic type token. So all the api's will ask the user name and pwd or u can covert to base code and pass it api's.
JWT token --> it a bearer type token , it will come from OKTA. so no need to mention the user name and pwd, it will verify the token from the configuration setup.

@configuration --> will start first when the appication runs 


SpringApplication#run bootstraps a spring application as a stand-alone application from the main method. It creates an appropriate ApplicationContext instance and load beans. It also runs embedded Tomcat server in Spring web application.




