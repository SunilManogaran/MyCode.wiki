package Java_Practice;

import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.Stream;

import static java.util.List.of;
import static java.util.stream.Collectors.*;

public class Pratice3 {

    public static void main(String[] args) {
          separationOfEvenOddNumberInMap();
        separationOfEvenOddNumberInList();
         removeDuplicate();
         charFrequency();
         wordFrequency();
         reverseSortList();
          joinListOfStrings();
          multipleOf5();
           minMaxFromList();
           mergeUnsortedArrayIntoSorted();

            min3max3();

            isAnagram();
           sumOf();
          secondLargestNumberFromList();
          sortByLengthOfList();
           calculateAndSumAndAverage();
           commonElements();
           reverseEachWord();
           reversedArray();
         mostRepeatedElement();
          stringsStartsWithNumber();
           extractDuplicateElements();
          duplicateCharactersInString();
            firstRepeatedCharacter();
          firstNonRepeatingCharacter();
         firstTenOddNumbers();
          generateFibonacciSeries();
          lastElementInTheArray();
        calculatePersonAgeInYear();
        findLarestStringByLength();
    }

    private static void findLarestStringByLength() {
        List<String> stringList=List.of("a","asafasfbc","abcd");
       String latest= stringList.stream().max(Comparator.comparing(String::length)).get();
        System.out.println(latest);
    }

    private static void calculatePersonAgeInYear() {

        LocalDate birthDate = LocalDate.of(1994, 10, 19);
        LocalDate currentDate = LocalDate.now();
        long age = ChronoUnit.YEARS.between(birthDate, currentDate);
        System.out.println(age);
    }

    private static void lastElementInTheArray() {
        List<Integer> duplicateElements = of(0, 1, 2, 3, 4, 5);
        int a = duplicateElements.stream().skip(duplicateElements.size() - 1).findFirst().get();
        System.out.println(a);
    }

    private static void generateFibonacciSeries() {

        Stream.iterate(new int[]{0, 1}, t -> new int[]{t[1], t[0] + t[1]}).limit(10).map(a -> a[0]).forEach(System.out::println);

    }

    private static void firstTenOddNumbers() {
        Stream.iterate(1, i -> i + 2).limit(10).forEach(System.out::println);
    }

    private static void firstNonRepeatingCharacter() {
        String tempStr = "rohitrohi";
        String s = Stream.of(tempStr.split("")).filter(a -> tempStr.indexOf(a) == tempStr.lastIndexOf(a)).findFirst().get();
        System.out.println(s);
    }

    private static void firstRepeatedCharacter() {
        String word = "rohttoh";
        Set<String> set = new LinkedHashSet<>();
        String ai = Stream.of(word.split("")).filter(a -> !set.add(a)).findFirst().get();
        System.out.println(ai);
    }

    private static void duplicateCharactersInString() {
        String word = "rohttoh";
        Set<String> set = new LinkedHashSet<>();
        Stream.of(word.split("")).filter(a -> !set.add(a)).forEach(System.out::println);
    }

    private static void extractDuplicateElements() {
        List<Integer> duplicateElements = of(1, 2, 2, 2, 3, 3, 4, 5, 1, 1, 56, 7, 8, 9, 10);

        Set<Integer> set = new LinkedHashSet<>();
        duplicateElements.stream().filter(a -> !set.add(a)).distinct().forEach(System.out::println);

        List<Integer> extractDuplicateElements = duplicateElements.stream()
                .filter(element -> duplicateElements.indexOf(element)
                        != duplicateElements.lastIndexOf(element))
                .distinct()
                .collect(toList());


        System.out.println("extract duplicates elements from " + extractDuplicateElements);

    }

    private static void stringsStartsWithNumber() {

        List<String> languageList = of("java", "c++", "c", "1C sharp", "python", "5kotlin", "scala");
        languageList.stream().filter(a -> Character.isDigit(a.charAt(0))).forEach(System.out::println);

    }

    private static void mostRepeatedElement() {
        int[] elements = new int[]{2, 3, 1, 4, 4, 1, 4, 333, 3, 333, 2, 2, 2, 5, 222};
        Map<Integer, Long> map = Arrays.stream(elements).boxed().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        int most = map.entrySet().stream().sorted(Collections.reverseOrder(Map.Entry.comparingByValue())).findFirst().get().getKey();
        System.out.println(most);

        //option 2 (Simple)
        int most2 = map.entrySet().stream().max(Map.Entry.comparingByValue()).get().getKey();
        System.out.println(most2);
    }

    private static void reversedArray() {
        int[] numberArray = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        int[] after = IntStream.rangeClosed(1, numberArray.length).map(a -> numberArray[numberArray.length - a]).toArray();
        System.out.println(Arrays.toString(after));
    }

    private static void reverseEachWord() {
        String stmt = "java is OOP language";

        String join = Stream.of(stmt.split(" ")).map(a -> {
            StringBuilder b = new StringBuilder(a);
            return b.reverse().toString();
        }).collect(joining(" "));

        System.out.println(join);
    }

    private static void commonElements() {
        List<Integer> oneToTen = of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        List<Integer> twoToTen = of(2, 3, 4, 5, 6, 7, 8, 9, 10);
        oneToTen.stream().filter(a -> twoToTen.contains(a)).forEach(System.out::println);

    }

    private static void calculateAndSumAndAverage() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        int sum = randomNumbers.stream().reduce(0, Integer::sum);
        Double avg = randomNumbers.stream().collect(Collectors.averagingInt(Integer::intValue));
        System.out.println(avg + "  " + sum);

        IntSummaryStatistics intSummaryStatistics = randomNumbers.stream().collect(Collectors.summarizingInt(Integer::intValue));

        System.out.println(intSummaryStatistics.getSum());
        System.out.println(intSummaryStatistics.getAverage());
    }

    private static void sortByLengthOfList() {
        List<String> languageList = of("java", "c++", "c", "C sharp", "python", "kotlin", "scala");
        languageList.stream().sorted(Comparator.comparing(String::length)).forEach(System.out::println);
    }

    private static void secondLargestNumberFromList() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        long s = randomNumbers.stream().sorted(Comparator.reverseOrder()).skip(1).findFirst().get();
        System.out.println("find 2 large  ---- > " + s);
    }

    private static void sumOf() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        long sum = randomNumbers.stream().reduce(0, Integer::sum);
        System.out.println("Sum ---- > " + sum);
    }

    private static void isAnagram() {
        char[] splitIt = "listen".toCharArray();
        char[] splitIt2 = "silent".toCharArray();
        String a = "listen";
        String b = "silent";
        String dummyA = Stream.of(a.split("")).map(obj -> obj.toLowerCase()).sorted().collect(joining(""));

        String dummyB = Stream.of(b.split("")).map(obj -> obj.toLowerCase()).sorted().collect(joining(""));
        if (dummyA.equals(dummyB)) {
            System.out.println("Anagram ---- > ");
        }
    }

    private static void min3max3() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        randomNumbers.stream().sorted().limit(3).forEach(System.out::println);
        System.out.println("----------------------");

        randomNumbers.stream().sorted(Comparator.reverseOrder()).limit(3).forEach(System.out::println);


    }

    private static void mergeUnsortedArrayIntoSorted() {
        int[] a = new int[]{6, 1, 3};
        int[] b = new int[]{9, 2, 5};

        int[] c = IntStream.concat(Arrays.stream(a), Arrays.stream(b)).distinct().sorted().toArray();
        System.out.println(Arrays.toString(c));

        int[] randomNumbers = {12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43};
        int[] randomNumber2 = {4, 3, 2, 5, 6, 78, 98, 53, 90};

        int[] d = IntStream.concat(Arrays.stream(randomNumbers), Arrays.stream(randomNumber2)).distinct().sorted().toArray();
        System.out.println(Arrays.toString(d));

    }

    private static void minMaxFromList() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        long max = randomNumbers.stream().max(Comparator.naturalOrder()).get();
        long min = randomNumbers.stream().min(Comparator.naturalOrder()).get();

        IntSummaryStatistics summaryStatistics = randomNumbers.stream()
                .collect(summarizingInt(Integer::intValue));


        System.out.println(summaryStatistics.getMax());
        System.out.println(summaryStatistics.getMin());
        System.out.println(summaryStatistics.getCount());
        System.out.println(summaryStatistics.getSum());
        System.out.println(summaryStatistics.getAverage());
        System.out.println(max);
        System.out.println(min);

    }

    private static void multipleOf5() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        randomNumbers.stream().map(a -> a * 5).forEach(System.out::println);
        System.out.println("-------------");
        randomNumbers.stream().filter(a -> a % 5 == 0).forEach(System.out::println);
    }

    private static void joinListOfStrings() {
        List<String> languageList = of("java", "c++", "c", "C sharp", "python", "kotlin", "scala");
        String join = languageList.stream().collect(Collectors.joining(",", "[", "]"));
        System.out.println(join);
    }

    private static void reverseSortList() {
        List<Integer> randomNumbers = of(12, 32, 2, 4, 777, 5, 32, 890, 422, 44, 99, 43);
        randomNumbers.stream().sorted(Comparator.reverseOrder()).forEach(System.out::println);

    }

    private static void wordFrequency() {
        List<String> names = Arrays.asList("rohit", "urmila", "rohit", "urmila", "ram", "sham", "sita", "gita");
        Map<String, Long> fre = names.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        System.out.println(fre);
    }

    private static void charFrequency() {
        String name = "rohitroh";
        Map<String, Long> fre = Stream.of(name.split("")).collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
        System.out.println(fre);
    }

    private static void removeDuplicate() {
        List<Integer> oneToTen = of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 2, 3);
        List<Integer> distinct = oneToTen.stream().distinct().collect(Collectors.toList());
        System.out.println(distinct);

    }

    private static void separationOfEvenOddNumberInList() {
        List<Integer> oneToTen = of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        Collection<List<Integer>> list = oneToTen.stream().collect(collectingAndThen(Collectors.partitioningBy(a -> a % 2 == 0), Map::values));

        System.out.println(list);
    }

    private static void separationOfEvenOddNumberInMap() {

        List<Integer> oneToTen = of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        Map<Boolean, List<Integer>> map = oneToTen.stream().collect(partitioningBy(a -> a % 2 == 0));

        List<Integer> even = map.get(true);
        List<Integer> odd = map.get(false);

        System.out.println("Even " + even);
        System.out.println("Odd " + odd);

    }
}
