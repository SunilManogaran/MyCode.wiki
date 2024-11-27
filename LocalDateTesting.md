package Java8_2024;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.Date;

public class LocalDateTesting {
    public static void main(String[] args) {
        LocalDate localDate=LocalDate.now();
        //Date d=new Date();
        System.out.println(localDate);

        //Convert to String
        DateTimeFormatter dateTimeFormatter=DateTimeFormatter.ofPattern("yyyy-MM-dd");
        String localDateStr =localDate.format(dateTimeFormatter);

        System.out.println(localDateStr);


        LocalDate localDate1 = LocalDate.parse(localDateStr,dateTimeFormatter);
        System.out.println(localDate1);


        LocalTime t=LocalTime.now();
        System.out.println(t);

        LocalDateTime localDateTime = LocalDateTime.now();
        System.out.println(localDateTime);

        DateTimeFormatter dd=DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");
        String ddstr=localDateTime.format(dd);
        dd.format(localDateTime);
        System.out.println(dd.format(localDateTime));

        LocalDateTime localDateTime1 = LocalDateTime.parse(ddstr,dd);
        System.out.println(localDateTime1);



    }
}
