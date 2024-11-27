package Java_Practice;

import Java8_2024.Person;

import java.util.*;

public class EqualsHashCode {
    public static void main(String[] args) {
        Person p1= new Person("Liz",34,"chennai",15000f);
        Person p2= new Person("Wendi",54,"vellore",20000f);
        Person p3= new Person("Kathy",34,"madurai",35000f);
        Person p4= new Person("Bert",32,"karur",45000f);
        Person p5= new Person("Bill",34,"chennai1",17000f);
        Person p6= new Person("Robert",38,"Vellore1",19000f);
        Person p7= new Person("Liz",34,"chennai",15000f);
        List<Person> personList= Arrays.asList(p1,p2,p3,p4,p5,p6,p7);

        System.out.println(p1.equals(p7));
        Set<Person> personSet= new HashSet<>(personList);
      //  System.out.println(personSet);
        Map<Person,String> map= new HashMap<>();
        map.put(p1,"1");
        map.put(p2,"2");
        map.put(p3,"3");
        map.put(p4,"4");
        map.put(p5,"5");
        map.put(p6,"6");
        map.put(p7,"1");

      //  System.out.println(map);

        personList.stream().distinct().forEach(System.out::println);

    }
}
