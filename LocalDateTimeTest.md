package Java_Practice;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeFormatterBuilder;
import java.util.Locale;

public class LocalDateTimeTest {
    public static void main(String[] args) {
        //LocalDate to String
        LocalDateTime tt= LocalDateTime.now();
       DateTimeFormatter dd= DateTimeFormatter.ofPattern("dd/MM/yyyy");
       String date=tt.format(dd);
       System.out.println(date);


//
        String date1="31/Jan/2023";
        DateTimeFormatter dd1 = DateTimeFormatter.ofPattern("dd/MMM/yyyy");
        LocalDate ll1= LocalDate.parse(date1,dd1);

        System.out.println(ll1);


        DateTimeFormatter formatter =
                new DateTimeFormatterBuilder().parseCaseInsensitive().appendPattern("dd/MMM/yyyy").toFormatter();
        String date2="31/jan/2023";
        LocalDate ll= LocalDate.parse(date2,formatter);
        System.out.println(ll);
       LocalDateTime localDateTime=LocalDateTime.of(ll, LocalTime.of(0,0));


        System.out.println(localDateTime        );

        Notes n = new Notes();
        n.setDummy("");


    }
}
