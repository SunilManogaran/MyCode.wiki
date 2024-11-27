package Java8_2024;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class Streams4 {

    public static void main(String[] args) {

        Person p1= new Person("Liz",34,"chennai",15000f);
        Person p2= new Person("Wendi",54,"vellore",20000f);
        Person p3= new Person("Kathy",34,"madurai",35000f);
        Person p4= new Person("Bert",32,"karur",45000f);
        Person p5= new Person("Bill",34,"chennai1",17000f);
        Person p6= new Person("Robert",38,"Vellore1",19000f);
        Person p7= new Person("Liz",34,"chennai",15000f);
        List<Person> personList= Arrays.asList(p1,p2,p3,p4,p5,p6,p7);

        personList.stream().filter(p-> p.getAge()==34).collect(Collectors.toList()).forEach(System.out::println);

        Map<Integer,List<Person>> personMap=personList.stream().collect(Collectors.groupingBy(Person::getAge));

        System.out.println(personMap);

        Map<Integer,List<String>> nameMap=personList.stream().collect(Collectors.groupingBy(Person::getAge,Collectors.mapping(Person::getName,Collectors.toList())));

        System.out.println(nameMap);

       // Map<String,String> idNameMap=personList.stream().collect(Collectors.toMap(Person::getCity,Person::getName));
        //System.out.println(idNameMap);

        Map<Person,Long> identifyMap=personList.stream().collect(Collectors.groupingBy(Function.identity(),Collectors.counting()));
        System.out.println(identifyMap);

        Predicate<Person> predicate = p -> p.getAge()==34;
        Map<Boolean,List<String>> mapPart=personList.stream().collect(Collectors.partitioningBy(predicate,Collectors.mapping(m->m.getName(),Collectors.toList())));

        Map<Boolean,List<String>> mapPartGroup=personList.stream().collect(Collectors.groupingBy(p -> p.getAge()==34,Collectors.mapping(Person::getName,Collectors.toList())));

        System.out.println("mapPart " + mapPart );
        System.out.println("mapPartGroup " + mapPartGroup );


        Map<String,Long> identifyNameMap=personList.stream().map(Person::getName).collect(Collectors.groupingBy(Function.identity(),Collectors.counting()));
        System.out.println(identifyNameMap);

        int count= personList.stream().collect(Collectors.summingInt(Person::getAge));

        int countR = personList.stream().map(Person::getAge).reduce(0,(sum,age)->sum+age);
        int countR1=personList.stream().map(Person::getAge).reduce(0,Integer::sum);


        System.out.println(count);
        System.out.println(countR);
        System.out.println(countR1);
        //Max best option
        System.out.println(personList.stream().collect(Collectors.maxBy(Comparator.comparing(Person::getAge))));
        System.out.println(personList.stream().max((w1,w2)->w1.getAge()>w2.getAge()?1:-1).get());

        List<String> list1=Arrays.asList("SUNIL","AJISH","VARSHA","MANO","SELVI");
        List<String> list2=Arrays.asList("LATHA","SHESHU","TAVIN","VENKAT");
        List<String> list3=Arrays.asList("VENNI","JULIE","VINOTH");

        List<List<String>> stringList2=Arrays.asList(list1,list2,list3);

        List<String> stringlist=stringList2.stream().flatMap(Collection::stream).collect(Collectors.toList());
        System.out.println(stringlist);

        List<String> stringlist1=stringList2.stream().flatMap(List::stream).map(a->a.toLowerCase()).collect(Collectors.toList());
        System.out.println(stringlist1);

        personList.stream().distinct().forEach(System.out::println);

        list1.stream().limit(3).forEach(System.out::println);
        System.out.println("-----------------------------------------");
        long aCount=list1.stream().skip(3).count();
        System.out.println(aCount);

        PersonCity id1=new PersonCity(1,"Sunil","Vellore");
        PersonCity id2=new PersonCity(2,"Varsha","Chennai");
        PersonCity id3=new PersonCity(3,"Ajish","Chennai");
        PersonCity id4=new PersonCity(4,"Sunil","Vellore");

        List<PersonCity> listPerson=new ArrayList<>();
        listPerson.add(id1);
        listPerson.add(id2);
        listPerson.add(id3);
        listPerson.add(id4);

       // listPerson.stream().distinct().forEach(System.out::println);
        listPerson.stream().filter(distinctByKey(p-> p.getName() + p.getCity())).forEach(System.out::println);
    }
    public static <T> Predicate<T> distinctByKey(Function<? super T, Object> keyExtractor) {
        Map<Object, Boolean> seen = new ConcurrentHashMap<>();
        return t -> seen.putIfAbsent(keyExtractor.apply(t), Boolean.TRUE) == null;
    }


}
