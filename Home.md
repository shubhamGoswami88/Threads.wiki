# **Inter Thread Communication.**
Two threads can communicate with each other by using wait notify and notifyall methods.
* The thread which is expecting updation is responsible to call wait method then immediately the thread will enter into the waiting state
* Thread which is responsible to perform updation, After performing the updation it is responsible to call notify method then waiting thread will get that notification and continue its execution with those updated items.

# **wait notify and notify and notifyall method present in object class??** 
Because thread can call these methods on any java object that's why these object present in Object Class.
Ex-Student,Stack object.

* To call wait notify and notifyall methods on any object, thread should be owner of that object and have a lock of that object,and must have inside in synchronized area. 

* Hence we can call wait ,notify notifyall method only from the synchronized area other wise we will get run time exception **IllegalMonitorStateException**

* if a thread calls wait method of any object it immediately release the lock of that particular object and enter into waiting state.

* if a thread calls notify method on any object it releases the lock of that object but not immediately. 

* Accept wait notify and notify all there is no other  method where thread releases the lock.

***
**conclusion:-**
**which of the following is valid**

* if a thread calls wait method immediately it will enter into waiting state without releasing any lock-**Invalid**

* if a thread calls a wait method it releases the lock of that object but not immediately-**invalid**

* if thread calls wait method on any object it will releases all locks acquired by the threads and immediately enter into waiting state-**Invalid (in only releases lock only in corresponding object) **

* if thread call wait method on any object it immediately releases lock of that particulate object and enter into waiting state-**Valid**

* if a thread calls notify method on any objects it immediately releases lock of that particulate object-**Invalid**

* if thread call notify method on any object it releases the lock of that object but may not immediately-**valid**


















Wait No
# **IllegalMonitorStateException from notify**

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


***


# notify with object’s monitor

To fix the above case we have to obtain monitor for the lock using synchronized keyword:
`Object lock = new Object();

synchronized (lock) {

    // now we can notify other threads:

    lock.notify();
}`

System.out.println("Synchronized notify works!");

Now the exception is gone because we’ve got lock’s monitor:
Synchronized notify works!

# IllegalMonitorStateException from wait

The Object.wait() case is very similar to the problem with Object.notify(). Again we try to operate on lock without obtaining it’s monitor first:

System.out.println("In broken wait...");

`Object lock = new Object();

try {

    lock.wait();

} catch (InterruptedException | IllegalMonitorStateException e) {
  
  e.printStackTrace();

}`

And again the object’s monitor is in illegal state:

