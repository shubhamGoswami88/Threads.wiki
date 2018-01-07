**What is java.util.concurrent.Semaphore in java?**

A semaphore controls access to a shared resource by using permits in java.

    If permits are greater than zero, then semaphore allow access to shared resource.
    If permits are zero or less than zero, then semaphore does not allow access to shared resource.

These permits are sort of counters, which allow access to the shared resource. Thus, to access the resource, a thread must be granted a permit from the semaphore.
Java multi threads example to show you how to use **Semaphore **and **Mutex **to limit the number of threads to access resources.
1.	Semaphores – Restrict the number of threads that can access a resource. Example, limit max 10 connections to access a file simultaneously.
2.	Mutex – Only one thread to access a resource at once. Example, when a client is accessing a file, no one else should have access the same file at the same time.

**Semaphore has 2 constructors in java >**

    Semaphore(int permits)   

permits is the initial number of permits available.
This value can be negative, in which case releases must occur before any acquires will be granted, permits is number of threads that can access shared resource at a time. 
If permits is 1, then only one threads that can access shared resource at a time.

    Semaphore(int permits, boolean fair) 

permits is the initial number of permits available.
This value can be negative, in which case releases must occur before any acquires will be granted.
By setting fair to true, we ensure that waiting threads are granted a permit in the order in which they requested access.

**Semaphore’s acquire( ) method has 2 forms  in java:**

    void acquire( ) throws InterruptedException

Acquires a permit if one is available and decrements the number of available permits by 1.
If no permit is available then the current thread waits until one of the following things happen > 
>some other thread calls release() method on this semaphore or, 
>some other thread interrupts the current thread.

    void acquire(int permits) throws InterruptedException

Acquires permits number of permits if available and decrements the number of available permits by permits.
If permits number of permits are not available then the current thread becomes dormant until  one of the following things happens -
>some other thread calls release() method on this semaphore and available permits become equal to permits or,
>some other thread interrupts the current thread.


**Semaphore’s release( ) method has 2 forms  in java:**

    void release( )

  Releases a permit and increases the number of available permits by 1.
  For releasing lock by calling release() method it’s not mandatory that thread must have acquired permit by calling acquire() method.

    void release(int permits)

  Releases permits number of permits and increases the number of available permits by permits.
  For releasing lock by calling release(int permits) method it’s not mandatory that thread must have acquired permit by calling acquire()/acquire(int permit) method.

**Application of Semaphore in real world (for solving Producer Consumer problem in java) >**

Semaphore can be used for implementing Producer Consumer pattern in java.

But how Semaphore can be used for implementing Producer Consumer pattern?

Semaphore on producer is created with permit =1. So, that producer can get the permit to produce.
Semaphore on consumer is created with permit =0. So, that consumer could wait for permit to consume. [because initially producer hasn’t produced any product]

Producer gets permit by calling semaphoreProducer.acquire() and starts producing, after producing it calls semaphoreConsumer.release(). So, that consumer could get the  permit to consume.

**semaphoreProducer.acquire();**

**System.out.println("Produced : "+i);**

**semaphoreConsumer.release();**

Consumer gets permit by calling semaphoreConsumer.acquire() and starts consuming, after consuming it calls semaphoreProducer.release(). So, that producer could get the  permit to produce.

**semaphoreConsumer.acquire();**

**System.out.println("Consumed : "+i);**

**semaphoreProducer.release();**











