@FunctionalInterface, which is used to declare an interface as functional interface.
An interface which has only one abstract method is called functional interface.
It can have n number of Object methods , Static methods , Default methods  but only one Abstract method should be there.


List of important derived FunctionalInterfaces : 
------------------------------------------------------
BiConsumer -> takes 2 params and don't return -> uses accept method.
Consumer -> takes 1 param and don't return -> uses accept method.
Function -> takes 1 param and return 1 param -> uses apply method.
Predicate -> takes 1 param and return always boolean -> uses test method.
Supplier -> takes no param and return 1 value -> uses get method.

Optional in jdk8. It is a public final class and used to deal with NullPointerException in Java application

@NonNull 

-------------------------------------------------------


Can child class call the static method of interface ? 
Can child class call the static method of parent class without overriding ? 

Collectors Methods
Stream Methods
Optional Methods 


1. java 8 streams : stream methods you start to pratice full day . 
2. from tomo start the problems on interview as well as the docs file - each day min 10 to 15 qns 
-------------------------------------------------

java 8 stream methods : 

filter()
 
map()

flatmap () 

peek ()

findfirst () -> returns Optional

find any () -> returns Optional

anymatch()

allmatch ()

nonematch ()

skip ()

count () 

max ()

min ()

avg ()

reduce () 

distinct () 
When we call distinct method in streams incase of list of Strings or Int it will remove the dups , incase of list of objects then it will compare object all field values and then remove the duplicate object, if we need to remove the duplicate object based on certian fields then we should use below approach.

-->distinctByKeys  (https://stackoverflow.com/questions/42817884/java-8-how-to-get-distinct-list-on-more-than-one-property)
  
limit () 

sorted ()

foreach ()

takewhile() --> condition fails means will not go to next rec , pick up only success recs

dropwhile() --> condition fails to end of streams will pick up , skip the success recs

ofNullable --> 


collect(Collectors.ToList())

collect(Collectors.toMap(p->p.id,p->p.name))

collect(Collectors.ToSet())

collect(Collectors.groupingBy(Person :: getAge))

collect(Collectors.groupingBy(Person :: getAge, Collectors.Mapping(Person :: getName ,Collectors.toList)))

collect(Collectors.groupingBy (Function.identify, Collectors.counting));

IntSummaryStatistics intSummaryStatistics = collect (Collectors.summarizingInt(Integer::intvalue)) -> to give the summary of all functions (max, min , sum , avg , count ) in single process . 
       
	   System.out.println(intSummaryStatistics.getSum());
        System.out.println(intSummaryStatistics.getAverage());



Int [] array to Integer stream -> Arrays.Stream().boxed() , then we can use all stream methods as List<Integer>


comparing

collect(Collectors.partitioningBy (PredicateFunction); -> if you want to seperate the list into 2 based on condition , then partition will be useful. True will have one list , False will have one list 

Note : PartitionBy will be used to map the list of recs with boolean (true or false). So if the map key is boolean its better to use the partitioningBy instead of groupingBy. 


To Iterate Map we can use map.foreach((k,v) -> ) or for(Map.Entry<Boolean,List<Integer>> sa:oddEvenMap.entrySet()){
https://stackoverflow.com/questions/46898/how-do-i-efficiently-iterate-over-each-entry-in-a-java-map

Note : Inside streams we cannot change the outside reference variables like int and string , outside variables are considered as final inside streams. 

So if you want to change the outside reference variables inside streams then we should make them as AtomicInteger/AtomicReference then we can set the value

str = str.chars()        // IntStream
                .sorted()
                .collect(StringBuilder::new,
                        StringBuilder::appendCodePoint,
                        StringBuilder::append)
                .toString();
				
				
  map.put(i,map.getOrDefault(i,0)+1);
  
   map.computeIfAbsent(key, k -> new ArrayList<>());
   
   
 //Sort by values and pick only top k elements
     List<Integer> result = 
               elemCountMap.entrySet().stream()
                           .sorted((c1, c2) -> c2.getValue().compareTo(c1.getValue()))
                           .limit(k)
                           .map(i -> i.getKey())
                           .collect(Collectors.toList());
 


Sort the list with number 

sort the list with number in reverse order 

sort the list with String and reverse order 

sort the list of object fields with order and reverse order 

sort the map by keys 

sort the map by values 

sort the map of key object fields with order and reverseorder

sort the map of value object fields with order and reverseorder

NOTE : SET and LIST we can use the streams() directly , but map first we have to get the entryset() then use streams like map.entrySet().streams()

Once we iterate a map then if we do some operations like sort and all we need to collect as a Map that time we need to give as LinkedHashmap so that order will not change.

Map<String,Integer> sortByKeyMap=  map.entrySet().stream().sorted(Map.Entry.comparingByKey()).collect(Collectors.toMap(Map.Entry::getKey,Map.Entry::getValue,(e1, e2) -> e1, LinkedHashMap::new));
        
reverse order : 

map.entrySet().stream().sorted(Collections.reverseOrder(Map.Entry.comparingByKey()));
       		
https://stackoverflow.com/questions/109383/sort-a-mapkey-value-by-values

Comparator.reverseOrder() and Collections.reverseorder() both can be used to reverse order the simple list of int , double 


If you want to convert the int[] array to streams to use the methods then simple option is use Arrays.stream(array) or Intstream.of(array) then use all the methods of streams. Only thing in Intstream you cannot use the collector.summingInt properly 

When stream operations returns map like groupingBy or PartitionBy by default it will return the HashMap. If you want to change HashMap to linkedHashmap from this operations then you should use like below :

   collect(Collectors.groupingBy(Function.identity(),LinkedHashMap::new,Collectors.counting()))

From Collectors.ToMap function to return Linkedhashmap : 

   collect(Collectors.toMap(Map.Entry::getKey,Map.Entry::getValue,(e1,e2)->e1,LinkedHashMap::new))

partitioningBy : 
-----------------
Predicate<FRFundsCache> filterFhforGvaRecords = f -> (sourceSystemService.isFhfSourceSystem(f.getAccountingSystem()) || f.getAccountingSystem().equalsIgnoreCase("GVA"));
        Map<Boolean, List<FRFundsCache>> partitionedList = validFunds.stream().collect(Collectors.partitioningBy(filterFhforGvaRecords));
       
--------------------
Java 11 :
---------------------------------

String : 	

isBlank -> new method added in String , the isEmpty method only checks the length of the string, while the isBlank method also checks the characters of the string

String str="   ";
str.isEmpty() --> will return false , because it will only check the length == 0 
str.isBlank() --> will return true , it will check the both length and  characters if its no char then will return true .

Note : Both method not checked the null , so the String str = null , both method will throw an exception. so the right manner to use these methdos are
if (str != null && str.isBlank()) OR if (str != null && str.isEmpty()).

The best way to use these methods are StringUtils.isBlank and StringUtils.isEmpty . 

When you call with StringUtils it will first check the null and then actual function, so it will not throw an null expection.

you can use these methods depends on requirements. 


Strip -> Strip is advanced level of trim method which removes leading and trailing spaces with unicode as well .
StripLeading -> remove lead spaces 
StripTrailing -> removed tail spaces 

																		
---------------------------------

Practice : 

---------------------------------

Functional interfaces 5 : Done

Notes : in lambda expression , if more than one params in 	 then lambda expression should put () , in implentation if you use return key work then should use {};

		Operator opr = (x, y)-> {return x + y;}; - Valid 
        Operator opr2 = (x, y)->x + y; - Valid
       // Operator opr3 = (x, y)->return x + y; - In Valid 
        Operator opr4 = (int x, int y)-> {return x + y;}; - Valid
      //  Operator opr5 = x, y->x + y; - In Valid

Stream methods one by one and their uses ; 

Sorting and grouping by :

Optional : 

Stream methods to return Optional ;

Base64 : 

Stringjoiner : 

String joiner and Collection.joining do the same work , collection.joining will be used while iterating the collection.
String joiner can be used for induvidual string and collection as well.

LocalDateTime and conversion : 

java 11 :
