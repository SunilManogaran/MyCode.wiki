package Java_Practice;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class Practice2 {
final String name = "";

void name(){
     String name="abc";
}
    public static void main(String[] args) {
        findEvenNumbers();
        findOutNumbersStartWith1();
        findOutDuplicateElements();
        findFirstElement();
        findTotalNumberofElements();
        findMax();
        findFirstNonRepeatingChar();
        findFirstRepeatedChar();
        sortRecords();
       sortDecendingRecords();
        checkArrayElementsTwice(new int[]{1,2,3,1});
       getCurrentDate();
      findCube();
      sortMap();
      countEachElement();
        printEmptyList();
        findCountOfChars("amAZon");
        printEmptyList();
        String a="ABC";
        String b=a;
        b="ABCD";
        System.out.println(a);

        System.out.println(b);
    }

    private static void findCountOfChars(String a) {

       Map<String,Long> map= Stream.of(a.split("")).map(String :: toLowerCase).collect(Collectors.groupingBy(Function.identity(),LinkedHashMap::new,Collectors.counting()));
        System.out.println(map);
    }

    private static void printEmptyList() {
        List<String> list=Arrays.asList("AA", "BB", "AA", "CC");

        Optional.ofNullable(list).orElseGet(Collections::emptyList).stream().forEach(a -> System.out.println("Value " +  a));
     //another option
      //  Optional.ofNullable(list).get().stream().forEach(a -> System.out.println("Value " +  a));
        Optional<String> optionalS=Optional.empty();

    }

    private static void countEachElement() {

        List<String> names = Arrays.asList("AA", "BB", "AA", "CC");
        Map<String , Long> map= names.stream().collect(Collectors.groupingBy(Function.identity(),Collectors.counting())).entrySet().stream().filter(a-> a.getValue() >1 ).collect(Collectors.toMap(a->a.getKey(), a->a.getValue()));

       System.out.println(map);
    }

    private static void sortMap() {
        List<Notes> noteLst = new ArrayList<>();
        noteLst.add(new Notes(1, "note1", 11));
        noteLst.add(new Notes(2, "note2", 22));
        noteLst.add(new Notes(3, "note3", 33));
        noteLst.add(new Notes(4, "note4", 44));
        noteLst.add(new Notes(5, "note5", 55));

        noteLst.add(new Notes(6, "note4", 66));

      Map<String,Integer> map=  noteLst.stream().
              sorted(Comparator.comparing(Notes::getTagId).reversed()).
              collect(Collectors.toMap(Notes::getName,Notes::getTagId,(e1,e2)->e1,LinkedHashMap::new));

    System.out.println(map);
    }

    private static void findCube() {
        List<Integer> integerList = Arrays.asList(4,5,6,7,1,2,3);
        integerList.stream().map(a-> a*a*a ).filter(obj -> obj>50).forEach(System.out::println);
    }

    private static void getCurrentDate() {
        LocalDateTime l= LocalDateTime.now();
        System.out.println(l);
    }

    private static void checkArrayElementsTwice(int [] arr) {
        Set<Integer> a = new HashSet<>();
        boolean b = Arrays.stream(arr).filter(s -> !a.add(s)).count() > 0L;
        System.out.println(b);
    }

    private static void sortDecendingRecords() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
        myList.stream().sorted(Comparator.reverseOrder()).forEach(System.out::println);
    }

    private static void sortRecords() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
        myList.stream().sorted().forEach(System.out::println);
    }

    private static void findFirstRepeatedChar(){
        String input = "Java articles are Awesome";
        Map<String,Long> map=Stream.of(input.split("")).collect(Collectors.groupingBy(Function.identity(),LinkedHashMap::new,Collectors.counting()));
        String key=map.entrySet().stream().filter(e -> e.getValue() >1).findFirst().get().getKey();
        System.out.println(key);
    }
    private static void findFirstNonRepeatingChar() {
        String input = "Java articles are Awesome";
        Map<String,Long> map=Stream.of(input.split("")).collect(Collectors.groupingBy(Function.identity(),LinkedHashMap::new,Collectors.counting()));
        String key=map.entrySet().stream().filter(e -> e.getValue() ==1).findFirst().get().getKey();
        System.out.println(key);
    }

    private static void findMax() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
        myList.stream().max(Comparator.naturalOrder()).ifPresent(System.out::println);
    }

    private static void findTotalNumberofElements() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
       long count= myList.stream().count();
       System.out.println(count);
    }

    private static void findFirstElement() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
        myList.stream().findFirst().ifPresent(System.out::println);
    }

    private static void findOutDuplicateElements() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,98,32,15);
        Set<Integer> integerSet = new HashSet<>();
        myList.stream().filter(a -> !integerSet.add(a)).forEach(System.out::println);
    }

    private static void findOutNumbersStartWith1() {
        List<Integer> myList = Arrays.asList(10,15,8,49,25,98,32);
        myList.stream().map(a -> String.valueOf(a)).filter(a -> a.startsWith("1")).map(a -> Integer.parseInt(a)).forEach(System.out :: println);
    }

    private static void findEvenNumbers() {
        List<Integer> list = Arrays.asList(10,15,8,49,25,98,32);
        list.stream().filter(a -> a%2==0 ).forEach(System.out :: println);

    }
}
