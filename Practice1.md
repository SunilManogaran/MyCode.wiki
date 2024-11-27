package Java_Practice;

import java.time.LocalDate;
import java.time.temporal.ChronoField;
import java.time.temporal.ChronoUnit;
import java.util.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class Practice1 {

    public static void main(String[] args) {
        oddEvenNumbers();
        removeDups();
        findFrequency();
        findFrequencyofList();
        sortdecimalReverse();
        joinString();
        printMultiply();
        findMultiplies();
        findMaxMin();
        mergeLists();
        mergeListsDistinct();
        threeMaxMinNumbers();
        anagram();
        findSumofAlldigit();
        findSecondLargest();
        sortStringByLength();
        findSumAvg();
        findCommonElements();
        reverseWord();
        reverseArray();
        print10Even();
        findMostrepeated();
        findStartwithNumber();
        findDuplicate();
        duplicateChar();
        findFirstRepeatedChar();
        findFirstNonRepeatedChar();
        findLastElement();
        findAgeOfPerson();


        mapPrint();
    }

    private static void mapPrint() {
    HashMap<String,String> hash=new HashMap<>();
    hash.put("as","1212");
        hash.put("as1","12123");
        hash.put("as2","12124");
       System.out.println( hash.keySet());
       hash.entrySet().stream().map(obj -> obj.getKey()).forEach(System.out::println);
    }

    private static void findAgeOfPerson() {
        LocalDate birth = LocalDate.of(1994, 10, 19);
        LocalDate now = LocalDate.now();
        long age = ChronoUnit.YEARS.between(birth, now);
        System.out.println(age);
    }

    private static void findLastElement() {
        List<String> listOfStrings = Arrays.asList("One", "Two", "Three", "Four", "Five", "Six");
        String lastElement = listOfStrings.stream().skip(listOfStrings.size() - 1).findFirst().get();
        System.out.println(lastElement);
    }


    public static void oddEvenNumbers() {
        List<Integer> numberList = Arrays.asList(12, 15, 91, 22, 35, 81, 83, 77, 69, 10, 24, 53, 58, 14, 14, 48);
        Map<Boolean, List<Integer>> oddEvenMap = numberList.stream().collect(Collectors.partitioningBy(a -> a % 2 == 0));
        //option 1 to iterate MAP
        //you can't change the outside variables in streams
        AtomicInteger sum = new AtomicInteger();
        oddEvenMap.forEach((k, v) -> {
            if (k) {
                System.out.println("EVEN NUMBERS ------------- > ");
                v.add(12);
                System.out.println(v);
                sum.set(1);

            } else {
                System.out.println("ODD NUMBERS ------------- > ");
                v.add(13);
                System.out.println(v);
            }
        });

        //Option 2 to Iterate MAP
        //you can change the outside variables
        for (Map.Entry<Boolean, List<Integer>> sa : oddEvenMap.entrySet()) {
            if (sa.getKey()) {
                System.out.println("EVEN NUMBERS ------------- > ");
                sa.getValue().add(12);
                System.out.println(sa.getValue());
                //sum=sum+1;
            } else {
                System.out.println("ODD NUMBERS ------------- > ");
                sa.getValue().add(13);
                System.out.println(sa.getValue());
            }
        }
    }

    public static void removeDups() {
        List<Integer> integerList = Arrays.asList(12, 90, 00, 78, 712, 22, 12, 00, 79, 76, 01, 22);
        integerList.stream().distinct().forEach(System.out::println);

    }


    public static void findFrequency() {

        String company = "amazon";
        Map<Character, Long> map1 = company.chars().mapToObj(a -> (char) a).collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        System.out.println(map1);

        Map<String, Long> map2 = Stream.of(company.split("")).collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        System.out.println(map2);


        List<Character> characters = Arrays.asList('a', 'm', 'a', 'z', 'o', 'n');

        Map<Character, Long> map = characters.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

        System.out.println(map);

    }


    public static void findFrequencyofList() {
        List<String> stringList = Arrays.asList("Pen", "Eraser", "Note Book", "Pen", "Pencil", "Stapler", "Note Book", "Pencil");
        Map<String, Long> map = stringList.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        System.out.println(map);

    }

    public static void sortdecimalReverse() {
        List<Double> doubles = Arrays.asList(12.45, 23.58, 17.13, 42.89, 33.78, 71.85, 56.98, 21.12);
        //doubles.sort(Collections.reverseOrder());
        //List<Double> dummy=doubles.stream().sorted(Comparator.reverseOrder()).collect(Collectors.toList());
        Collections.sort(doubles, Collections.reverseOrder());
        System.out.println(doubles);
        //System.out.println(dummy);

    }

    public static void joinString() {
        List<String> stringList = Arrays.asList("one", "two", "three", "four", "five");
        String finalout = stringList.stream().collect(Collectors.joining(",", "[", "]"));
        System.out.println(finalout);
    }

    public static void printMultiply() {
        List<Integer> integerList = Arrays.asList(12, 13, 16, 18, 9, 4, 7);

        List<Integer> finalList = integerList.stream().map(a -> a * 5).collect(Collectors.toList());
        System.out.println(finalList);
    }

    public static void findMultiplies() {
        List<Integer> listOfIntegers = Arrays.asList(45, 12, 56, 15, 24, 75, 31, 89);
        listOfIntegers.stream().filter(a -> a % 5 == 0).forEach(System.out::println);

    }

    public static void findMaxMin() {

        List<Integer> listOfIntegers = Arrays.asList(45, 12, 56, 15, 24, 75, 31, 89);

        Optional<Integer> max = listOfIntegers.stream().max(Comparator.naturalOrder());
        Optional<Integer> min = listOfIntegers.stream().min(Comparator.naturalOrder());

        Optional<Integer> max1 = listOfIntegers.stream().collect(Collectors.maxBy(Comparator.naturalOrder()));
        Optional<Integer> min1 = listOfIntegers.stream().collect(Collectors.minBy(Comparator.naturalOrder()));

        System.out.println(max.get());
        System.out.println(min.get());
        System.out.println(max1.get());
        System.out.println(min1.get());

    }

    public static void mergeLists() {
        int[] a = new int[]{4, 2, 5, 1};

        int[] b = new int[]{8, 1, 9, 5};

        int[] c = IntStream.concat(Arrays.stream(a), Arrays.stream(b)).sorted().toArray();

        System.out.println(Arrays.toString(c));
    }

    public static void mergeListsDistinct() {
        int[] a = new int[]{4, 2, 5, 1};

        int[] b = new int[]{8, 1, 9, 5};

        int[] c = IntStream.concat(Arrays.stream(a), Arrays.stream(b)).sorted().distinct().toArray();

        System.out.println(Arrays.toString(c));
    }

    public static void threeMaxMinNumbers() {
        List<Integer> listOfIntegers = Arrays.asList(45, 12, 56, 15, 24, 75, 31, 89);
        List<Integer> minList = listOfIntegers.stream().sorted().limit(3).collect(Collectors.toList());
        List<Integer> maxList = listOfIntegers.stream().sorted(Comparator.reverseOrder()).limit(3).collect(Collectors.toList());
        System.out.println(minList);
        System.out.println(maxList);
    }

    public static void palindrome() {
        String s1 = "RaceCar";
        String s2 = "CarRace";

        System.out.println(new StringBuilder(s1).reverse().toString().equalsIgnoreCase(s1));

        System.out.println(new StringBuilder(s2).reverse().toString().equalsIgnoreCase(s2));
    }

    public static void anagram() {
        String s1 = "RaceCar";
        String s2 = "CarRace";
        s1 = Stream.of(s1.split("")).map(a -> a.toUpperCase()).sorted().collect(Collectors.joining());
        s2 = Stream.of(s2.split("")).map(a -> a.toUpperCase()).sorted().collect(Collectors.joining());
        if (s1.equals(s2)) {
            System.out.println("Both are anagram----------> S");
        }
    }

    public static void findSumofAlldigit() {
        int i = 15623;
        int a = Stream.of(String.valueOf(i).split("")).collect(Collectors.summingInt(Integer::parseInt));

        int g = Stream.of(String.valueOf(i).split("")).map(b -> Integer.parseInt(b)).collect(Collectors.summingInt(c -> c));

        System.out.println(a);
        System.out.println(g);


    }

    public static void findSecondLargest() {

        List<Integer> listOfIntegers = Arrays.asList(45, 12, 56, 15, 24, 75, 31, 89);
        int a = listOfIntegers.stream().sorted(Comparator.reverseOrder()).skip(1).findFirst().get();
        System.out.println(a);
    }

    public static void sortStringByLength() {
        List<String> li = Arrays.asList("hello", "bnymellon", "hi", "fedex", "l");
        Map<String, Integer> map = li.stream().collect(Collectors.toMap(a -> a, String::length));
        System.out.println(map);
        Set<String> set = new HashSet<>();
        Map<String, Integer> sortByKeyMap = map.entrySet().stream().sorted(Map.Entry.comparingByKey()).collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (e1, e2) -> e1, LinkedHashMap::new));
        System.out.println(sortByKeyMap);
        Map<String, Integer> sortByValueMap = map.entrySet().stream().sorted(Map.Entry.comparingByValue()).collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (e1, e2) -> e1, LinkedHashMap::new));
        System.out.println(sortByValueMap);

        List<String> stringList = map.entrySet().stream().sorted(Map.Entry.comparingByValue()).map(e -> e.getKey()).collect(Collectors.toList());
        System.out.println(stringList);

        //Optimised apporach
        List<String> sorted = li.stream().sorted(Comparator.comparing(String::length)).collect(Collectors.toList());
        System.out.println(sorted);
        System.out.println(li);
        Collections.sort(li, Comparator.comparing(String::length));
        System.out.println(li);
        //Reverse order
        map.entrySet().stream().sorted(Collections.reverseOrder(Map.Entry.comparingByKey()));
        map.entrySet().stream().sorted(Collections.reverseOrder(Map.Entry.comparingByValue()));
    }

    public static void findSumAvg() {
        int[] a = new int[]{45, 12, 56, 15, 24, 75, 31, 89};

        int c = IntStream.of(a).reduce(0, Integer::sum);

        System.out.println(Arrays.stream(a).sum());
        System.out.println(Arrays.stream(a).average().getAsDouble());
        System.out.println(c);

        double avg = IntStream.of(a).average().getAsDouble();
        System.out.println(avg);
        //findSumofAlldigit
    }

    public static void findCommonElements() {
        List<Integer> list1 = Arrays.asList(71, 21, 34, 89, 56, 28);

        List<Integer> list2 = Arrays.asList(12, 56, 17, 21, 94, 34);

        list1.stream().filter(a -> list2.contains(a)).forEach(System.out::println);

    }


    public static void reverseWord() {
        String str = "Java Concept Of The Day";
        String result = Stream.of(str.split(" ")).map(a -> {
            return new StringBuilder(a).reverse().toString();

        }).collect(Collectors.joining(" "));
        System.out.println(result);
    }

    public static void findSumNaturalnumbers() {
        IntStream.range(1, 11).sum();
    }

    public static void reverseArray() {
        int[] array = new int[]{5, 1, 7, 3, 9, 6};
        int[] reveredArray = IntStream.rangeClosed(1, array.length).map(i -> array[array.length - i]).toArray();
        System.out.println(Arrays.toString(reveredArray));


    }

    public static void print10Even() {
        IntStream.rangeClosed(1, 10).map(i -> i * 2).forEach(System.out::println);
    }

    public static void findMostrepeated() {
        List<String> listOfStrings = Arrays.asList("Pen", "Eraser", "Note Book", "Pen", "Pencil", "Pen", "Note Book", "Pencil");

        String repeat = listOfStrings.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting())).entrySet().stream().max(Map.Entry.comparingByValue()).get().getKey();
        System.out.println(repeat);
    }

    public static void findStartwithNumber() {
        List<String> listOfStrings = Arrays.asList("One", "2wo", "3hree", "Four", "5ive", "Six");

        listOfStrings.stream().filter(i -> Character.isDigit(i.charAt(0))).forEach(System.out::println);
    }

    public static void findDuplicate() {
        List<Integer> listOfIntegers = Arrays.asList(111, 222, 333, 111, 555, 333, 777, 222);
        HashSet<Integer> unique = new HashSet<>();
        listOfIntegers.stream().filter(a -> !unique.add(a)).forEach(System.out::println);
    }

    public static void duplicateChar() {
        String inputString = "Java Concept Of The Day".replaceAll("\\s+", "").toLowerCase();
        HashSet<String> unique = new HashSet<>();
        Stream.of(inputString.split("")).filter(a -> !unique.add(a)).distinct().forEach(System.out::println);

    }

    public static void findFirstRepeatedChar() {

        String inputString = "Java Concept Of The Day".replaceAll("\\s+", "").toLowerCase();
        Map<String, Long> map = Stream.of(inputString.split("")).collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()));
        String repeat = map.entrySet().stream().filter(a -> a.getValue() > 1).findFirst().get().getKey();
        System.out.println(repeat);
    }

    public static void findFirstNonRepeatedChar() {

        String inputString = "Java Concept Of The Day".replaceAll("\\s+", "").toLowerCase();
        Map<String, Long> map = Stream.of(inputString.split("")).collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()));
        String repeat = map.entrySet().stream().filter(a -> a.getValue() == 1).findFirst().get().getKey();
        System.out.println(repeat);
    }
}


