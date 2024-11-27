package Java_Practice;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.stream.Collectors;

public class BNP {


static  final int cc=10;
    public static int getAvg(List<Integer> li){

        int x = 0;
        for(int i =0 ; i<li.size();i++){
            x+=li.get(i);
        }

        return x/li.size();
        
         
    }

    public static List<String> getValues(){
        List<String> inputList=List.of("a","b","c");
        Map<String,String> inputMap= new HashMap<>();
        inputMap.put("a","AAAA");
        inputMap.put("b","BBBB");
        inputMap.put("d","DDDD");

       return inputMap.entrySet().stream().filter(b -> inputList.contains(b.getKey())).map(b -> b.getValue()).collect(Collectors.toList());

    }
   /* public  void method (Object obj){
        System.out.println("Object called");
    }*/
    public final void method (String a){
        System.out.println("String called");
    }


    public static void ss(){
      int a = cc;
    }
    public static void main(String[] args) {
         int a=10;
       int avg= getAvg(List.of(12,14,15,17));
       System.out.println( getValues());
     //   int abc=10;
       new BNP().method(null);
     //  System.out.println(abc);
    }
}

class BNPChild extends  BNP{


}
