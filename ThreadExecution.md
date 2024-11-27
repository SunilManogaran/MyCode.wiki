package Java8_2024;

import java.util.Date;
import java.util.concurrent.*;

public class ThreadExecution implements  Runnable{

    private String name;
    private int age;

    private int id;

    public ThreadExecution(String name, int age, int id) {
        this.name = name;
        this.age = age;
        this.id = id;
    }

    @Override
    public void run() {

        try {

            System.out.println(new Date() + " "+Thread.currentThread().getName()+" Started job " + name +" " +  age + " " + id);
            Thread.sleep(3000);
            if (id == 6){
                throw new RuntimeException();
            }
            System.out.println(new Date() + " "+Thread.currentThread().getName()+ " Triggered job " + name +" " +  age + " " + id);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }catch(Exception e){
         System.out.println(Thread.currentThread().getName() + " Execption occured");
        }

    }


    public static void main(String[] args) throws InterruptedException {

            ThreadPoolExecutor executor= (ThreadPoolExecutor) Executors.newFixedThreadPool(5);
        ExecutorService executorService = Executors.newFixedThreadPool(5);

        for (int i=1;i<21;i++){
            ThreadExecution threadExecution=new ThreadExecution("Sunil"+i,20+i,i);
            executorService.execute(threadExecution);
            //Option 1
            //executorService.execute(threadExecution);

            //Option 2
            //executor.execute(threadExecution);

            //Option 3
            //CompletableFuture.runAsync(threadExecution,executorService);

        }

        System.out.println("After loop");


        executor.shutdown();
        if (!executor.awaitTermination(43200, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }

    }
}
