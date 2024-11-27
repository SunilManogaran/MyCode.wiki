package Java8_2024;

import java.util.ArrayList;
import java.util.Date;
import java.util.List;
import java.util.concurrent.*;
import java.util.stream.Collectors;

public class ThreadExecutionWithReturn {

    private String name;
    private int id;

    private int bonus;
    private int salary;

    public ThreadExecutionWithReturn(String name, int id, int bonus, int salary) {
        this.name = name;
        this.id = id;
        this.bonus = bonus;
        this.salary = salary;
    }

    public ThreadExecutionWithReturn() {
    }

    @Override
    public String toString() {
        return "ThreadExecutionWithReturn{" +
                "name='" + name + '\'' +
                ", id=" + id +
                ", bonus=" + bonus +
                ", salary=" + salary +
                '}';
    }

    public ThreadExecutionWithReturn getData(String name, int id , int bonus, int salary) {

        System.out.println(new Date() + " "+Thread.currentThread().getName()+" Started job " + name +" " +  salary + " " + id);
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
        return new ThreadExecutionWithReturn(name , id,bonus + 1000 , salary);
    }

    public static void main(String[] args) throws InterruptedException {
        List<ThreadExecutionWithReturn> threadExecutionWithReturnList=new ArrayList<>();
        List<CompletableFuture<ThreadExecutionWithReturn>> completableFutureList = new ArrayList<>();
        List<Integer> integerList = List.of(1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20);
        ThreadExecutionWithReturn obj=new ThreadExecutionWithReturn();
        ThreadPoolExecutor executor = (ThreadPoolExecutor) Executors.newFixedThreadPool(5);

        //call multithreading by stream
        List<CompletableFuture<ThreadExecutionWithReturn>> completableFutureList2 =  integerList.stream().map(in -> CompletableFuture.supplyAsync(() -> obj.getData("Sunil_"+in,in,in,1000),executor)).collect(Collectors.toList());
        List<ThreadExecutionWithReturn> ex=completableFutureList2.stream().map(in -> in.join()).collect(Collectors.toList());
        System.out.println(ex);


        //call multithreading by loop
        for (int i=1;i<21;i++){
            int a=i;
           // threadExecutionWithReturnList.add(obj.getData("Sunil_"+i,i,i,1000));
            completableFutureList.add(CompletableFuture.supplyAsync(()->obj.getData("Sunil_"+a,a,a,1000),executor));
        }
        //option 1 (if exception handled properly we can use option 1 directly )
        List<ThreadExecutionWithReturn> list2=completableFutureList.stream().map(obj1 -> obj1.join()).collect(Collectors.toList());



        //option 2
            //step 1
        CompletableFuture<Void> allFutures = CompletableFuture.allOf(completableFutureList.toArray(new CompletableFuture[completableFutureList.size()]));
            //step 2
        CompletableFuture<List<ThreadExecutionWithReturn>> list4 = allFutures.thenApply(v ->
                completableFutureList.stream().
                        map(future -> future.join()).
                        collect(Collectors.toList())
        );
        try {
            System.out.println(list4.get());
        } catch (ExecutionException e) {
            throw new RuntimeException(e);
        }
    }

}
