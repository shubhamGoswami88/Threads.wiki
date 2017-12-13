
**IllegalMonitorStateException from notify**

The case occurs when you try to call Object.notify() or Object.notifyAll() from outside of synchronization block. In the following code, we create an object that will be our lock, but we will not acquire it’s monitor using synchronized keyword and try to notify other threads waiting on this thread’s monitor to resume work:

`System.out.println("In broken notify...");

Object lock = new Object();

try {

    lock.notify();

} catch (IllegalMonitorStateException e) {
   
 e.printStackTrace();

}`

We don’t own lock object’s monitor so it throws an exception:!

java.lang.IllegalMonitorStateException
	at java.lang.Object.notify(Native Method)
	at threadsandconcurrency.IllegalStateOfException.run(IllegalStateOfException.java:9)
