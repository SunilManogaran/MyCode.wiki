package Java8_2024;

import org.apache.commons.lang3.StringUtils;

import java.util.HashMap;
import java.util.Map;

public class EnumTesting {
    public enum ENTITYTABLE {

        LEDGER("OOFAF.TBL_FAF_FUND_LEDGER"),
        HOLDINGS("OOFAF.TBL_FAF_FUND_HOLDINGS"),
        DAILYHOLDINGS("OOFAF.TBL_FAF_FUND_HOLDINGS_DAILY"),
        TRANSACTIONS("OOFAF.TBL_FAF_FUND_TRANSACTIONS"),
        CAPSTOCK("OOFAF.TBL_FAF_FUND_CAPSTOCK"),
        DIVINCOME("OOFAF.TBL_FAF_FUND_DIVIDEND_INCOME"),
        INTINCOME("OOFAF.TBL_FAF_FUND_INTEREST_INCOME"),
        RGL("OOFAF.TBL_FAF_FUND_REALIZED_GAIN_LOSS"),
        UNSETTLEDTRADES("OOFAF.TBL_FAF_FUND_UNSETTLED_TRADES"),
        FRCSM("OOXRS.TBL_FR_CLIENT_SEC_MASTER"),
        VSM("OOXRS.VW_FR_SECURITY_MASTER"),
        PAYABLERECEIVABLES("OOFAF.TBL_FAF_FUND_PAYABLE_RECEIVABLES"),
        COLLATERAL("OOFAF.TBL_FAF_COLLATERAL");


        private String tablename;

        ENTITYTABLE(String tablename) {
            this.tablename = tablename;
        }

        public static String getTableName(String type) {
            for (ENTITYTABLE et : ENTITYTABLE.values()) {
                if (StringUtils.equalsIgnoreCase(type, et.name())) {
                    return et.tablename;
                }
            }
            return null;
        }
    }
    enum days{
    MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY,SATURDAY,SUNDAY;
    }

    enum directions{
    EAST,WEST,SOUTH,NORTH
    }

    enum tablePairs{
        HOLDINGS(1),TRANSACTION(2),LEDGER(3);

        int a;

        private tablePairs(int value){
            this.a=value;
        }

        private int getValue() {
            return a;
        }

        public static tablePairs getTable(int i){
           for(tablePairs t: tablePairs.values()){
               if(t.getValue()==i){
                   return t;
               }

           }
            return null;
        }


    }

    enum multipleParams{

        HOLD(1,"Hold","OOFAF"),LEDGER(2,"Ledger","OOXRS"),TRANS(3,"Tran","OOFAF");

        int id;
        String name;
        String schema;

        private multipleParams(int a,String n,String s){
            this.id=a;
            this.name=n;
            this.schema=s;
        }

         int getId(){
            return this.id;
        }
        String getName(){
            return this.name;
        }
        String getSchema(){
            return this.schema;
        }

        public static multipleParams getObj(int i){
            for(multipleParams m : multipleParams.values()){
                if(m.getId()==i){
                    return m;
                }
            }
            return null;
        }

        public static multipleParams getObjByName(String n){
            for(multipleParams m : multipleParams.values()){
                if(m.getName().equals(n)){
                    return m;
                }
            }
            return null;
        }
    }

    public static void main(String[] args) {

    days d=days.MONDAY;

       days[] arrd= days.values();

       if(d.toString().equals("MONDAY")){
           System.out.println("Monday");
       }
       for(days d1:arrd){
           System.out.println(d1);
       }

      directions n= directions.NORTH;
      directions s= directions.SOUTH;

        tablePairs h=  tablePairs.HOLDINGS;

        for (tablePairs g:tablePairs.values()){
            System.out.println(g);
            System.out.println(g.getValue());
        }

        tablePairs tt=tablePairs.getTable(1);

        System.out.println(tt);
Map<String,Integer> sMap= new HashMap<>();

String mm=tt.name();
        System.out.println(tt.name());

        System.out.println("--------------------------------");

       multipleParams m=multipleParams.getObj(1);
        System.out.println(m);


        multipleParams m1=multipleParams.getObjByName("Ledger");
        System.out.println(m1);


        String n12="Ledger";

        System.out.println( multipleParams.valueOf(n12.toUpperCase()).schema);
    }

}
