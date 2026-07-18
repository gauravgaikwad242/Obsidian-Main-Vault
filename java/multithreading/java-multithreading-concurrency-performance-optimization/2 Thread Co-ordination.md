`Stop thread from another thread`

- why do we want to 
![[Pasted image 20260614180753.png]]

### 1. Thread.interrupt()
- we can send interrupt signal from thread A to thread B
- ![[Pasted image 20260614181013.png]]
- When can we interrupt 
	1. if the thread is executing a method that throws an interrupttedException 
	2. if the threads code is handling the interrupt signal Explicitly 

1. here interrupting made the sleep time to ignored 

```java 
public class Main {

    public static void main(String[] args) {
        InterruptedThread thread = new InterruptedThread();
        thread.setName("new thread");
        thread.start();
        thread.interrupt();

    }

    public static class InterruptedThread extends Thread {

        @Override
        public void run() {
            try {
                Thread.sleep(10000);
                System.out.println(Thread.currentThread().getName());
            } catch (InterruptedException e) {
                System.out.println("Thread interrupted: " + e.getMessage());
            }
        }
    }
}
```

2. interruption for long running tasks 

```java 
import java.math.BigInteger;

/**
 * Thread Termination & Daemon Threads
 * https://www.udemy.com/java-multithreading-concurrency-performance-optimization
 */
public class Main2 {

    public static void main(String[] args) {
        Thread thread = new Thread(new LongComputationTask(new BigInteger("200000"), new BigInteger("100000000")));

        thread.start();
        thread.interrupt();
    }

    private static class LongComputationTask implements Runnable {
        private BigInteger base;
        private BigInteger power;

        public LongComputationTask(BigInteger base, BigInteger power) {
            this.base = base;
            this.power = power;
        }

        @Override
        public void run() {
            System.out.println(base + "^" + power + " = " + pow(base, power));
        }

        private BigInteger pow(BigInteger base, BigInteger power) {
            BigInteger result = BigInteger.ONE;

            for (BigInteger i = BigInteger.ZERO; i.compareTo(power) != 0; i = i.add(BigInteger.ONE)) {
                if (Thread.currentThread().isInterrupted()) {
                    System.out.println("Prematurely interrupted computation");
                    return BigInteger.ZERO;
                }
                result = result.multiply(base);
            }

            return result;
        }
    }
}

```

3. Demon Threads 
	- demon threads are that we dont care if they are stopped not gracefully also, like file saving thread in text editor.
	- so even if the demon thread is blocked we want to exit the application 
	- for this make `thread.setDaemon(true)`

```java 
import java.math.BigInteger;

/**
 * Thread Termination & Daemon Threads
 * https://www.udemy.com/java-multithreading-concurrency-performance-optimization
 */
public class Main3 {

    public static void main(String[] args) throws InterruptedException {
        Thread thread = new Thread(new LongComputationTask(new BigInteger("200000"), new BigInteger("100000000")));

        thread.setDaemon(true);
        thread.start();
        Thread.sleep(100);
        thread.interrupt();
    }

    private static class LongComputationTask implements Runnable {
        private BigInteger base;
        private BigInteger power;

        public LongComputationTask(BigInteger base, BigInteger power) {
            this.base = base;
            this.power = power;
        }

        @Override
        public void run() {
            System.out.println(base + "^" + power + " = " + pow(base, power));
        }

        private BigInteger pow(BigInteger base, BigInteger power) {
            BigInteger result = BigInteger.ONE;

            for (BigInteger i = BigInteger.ZERO; i.compareTo(power) != 0; i = i.add(BigInteger.ONE)) {
                result = result.multiply(base);
            }

            return result;
        }
    }
}

```