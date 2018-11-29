## Callable and Future

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class MyCallable implements Callable <String>{

    private int id;

    public MyCallable(int id){
        this.id = id;
    }

    @Override
    public String call() throws Exception {
        Thread.sleep(2000);
        return "Id: " + id;
    }
}

public class TestCallable {

    public static void main(String[] args) {
        ExecutorService es = Executors.newFixedThreadPool(3);
        List<Future<String>> list = new ArrayList<>();

        for (int i = 1; i <= 10 ; i++) {
            Future<String> future = es.submit(new MyCallable(i));
            list.add(future);
        }

        for (Future<String> future: list) {
            try {
                System.out.println(future.get());
            } catch (InterruptedException e) {
                e.printStackTrace();
            } catch (ExecutionException e) {
                e.printStackTrace();
            }
        }
        es.shutdown();
    }
}
```