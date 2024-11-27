JAVA : 

Internal Architecture  of JAVA code works : 

    Use of Setting PATH :  When ur doing a java code file that can be executed via command line like javac file.java and java file  or By using eclipse but for both u should set the JAVA home in path. If u java file is inside the jdk/bin filder then u no need to set the path and all.
    What happens in compile time : when u run the command (javac file.java or eclipse internally using these commands ) it will check for the syntax and compile time error like IO exception , SQL exception and it will convert the .java files into the .class files in the same folder and converts the java code into bytecode.
	What happens in run time : 	when u run the command (java file or eclipse internally using these commands ) it will take the .class file with  main method and below steps to be excecuted : 
								Classloader: is the subsystem of JVM that is used to load class files.
								Bytecode Verifier: checks the code fragments for illegal code that can violate access right to objects.
								Interpreter: read bytecode stream then execute the instructions.

								
	How many memories inside JVM : 
						
								1. Method area − The method area stores the class code: code of the variables and methods. 
								2. Heap - The Java objects are created in this area runtime,all instance variables will be stored in heap memory.
										  If heap space is full, Java throws java.lang.OutOfMemoryError
								3. Stack - While running methods the results are stored in the stack memory. 
										   PC registers− These contain the address of the instructions of the methods.It contains primitive values that are specific to a method and references to objects that are in a heap, referred from the method. 
										   If this memory is full, Java throws java.lang.StackOverFlowError
								4. Native method stacks− Similar to Java stack, native methods are executed on the Native method stacks.
								5. Program Counter Register - Each JVM thread which carries out the task of a specific method has a program counter register associated with it. 
								String constant pool 
								reference : https://www.baeldung.com/java-stack-heap
								
	String constant pool memory : 
	                            https://www.youtube.com/watch?v=xldyBBdpknM	
	
	Exceptions : 
	
	
	The simple and obvious way to use the new try-with-resources functionality is to replace the traditional and verbose try-catch-finally block.
	
	
	Inter thread communication : 
	
	
	
	JAVA sample codes : 
	
	
	
	
	
	O(n) data Structures : 
		
	
	
	Java 8 : 
	Lamda Expression : We can use lamda expression for implementing the method from the interface simply . 
	
					   ex : java8interface j1=(d)-> {
							System.out.println("Drawing ");
							return d;  
							};
						here its better to use the {} all executions. and if using {} then u should return for that method.
	
	
	
	Streams : It has many methods which simplifies the lot of code , before that we should know about the methods are available in Streams.
	
			  Streams mainly used for list , set kind of collections not for maps.
			  
			  Streams method can be used by list.stream().Methods
			  
		     
              Methods : filter --> used to filter or write the conditions like fields should not null , length condition , kind of filterations can be used here.
						map --> used for manipulate the fields like filed*1 , or convert to int or changing the values etc.
						count --> used to count the values
						distinct --> used to remove the duplicates.
						limit --> u can specify the limit to show or process
						maptoInt --> used for get the statistics 
						Groupby functions can be done
						sorted --> used to sort the fields and object fields
			
			
			ex : numbers.stream()
                                .map(s -> Integer.valueOf(s))
                                .filter(number -> number % 2 == 0)
                                .collect(Collectors.toList());
	     
	
				After all the process is u can use the .collect(Collectors.toList()) to convert it as list.
				
			
			To print the list : 
								1. li.forEach(System.out::println);
								2. li.forEach((n)->System.out.println(n));
		
			Sort an Object based on its fields : refer (https://www.baeldung.com/java-8-sort-lambda)
						
						u can use Sort without lamda (preferred): 
									
									* name.stream().sorted(Comparator.comparing(Model :: getName).reversed().thenComparing(Model :: getId)).collect(Collectors.toList()).forEach(n -> System.out.println(n.getName() + " " + n.getId() ));;
																		(OR)
								    * name.sort(Comparator.comparing(Model :: getName).reversed().thenComparing(Model :: getId));
									
									both are same , just like first one will be streams.sorted , second one will be list.sort but second one will be sort on same list and first one will not change the original it will give new list.
									
						u can sort with  lamda : 
						
									* name.sort((Model m11 , Model m21)-> m21.getName().compareTo(m11.getName()));
									
									if u want reverse order means u can change fields there in the compareto method.
		
			
			Groupby : https://dzone.com/articles/java-8-steaming-example-with-csv-file?utm_source=DZone&utm_medium=article&utm_campaign=Java%208
					
					  https://dzone.com/articles/all-things-java-8
	
	Lombok dependency : Its used to reduce the code for model classes like getter and setter , logs declaration , noiracons, pramorgscons , equals hascode method , tostring method like that . 
						here we can use the annotations for all. @data is wrapper of all these features
	
	BRL:
	
	Submit-ID : XBBN5GZ
	
	VDS :
	
	Syed Ali: 
	
	PAC\XBBN5GZ
	
	Manoselvi@123
	
	4090
	
	
	
	
	
	
	