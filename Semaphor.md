**What is java.util.concurrent.Semaphore in java?**

A semaphore controls access to a shared resource by using permits in java.

    If permits are greater than zero, then semaphore allow access to shared resource.
    If permits are zero or less than zero, then semaphore does not allow access to shared resource.

These permits are sort of counters, which allow access to the shared resource. Thus, to access the resource, a thread must be granted a permit from the semaphore.
Java multi threads example to show you how to use **Semaphore **and **Mutex **to limit the number of threads to access resources.
1.	Semaphores – Restrict the number of threads that can access a resource. Example, limit max 10 connections to access a file simultaneously.
2.	Mutex – Only one thread to access a resource at once. Example, when a client is accessing a file, no one else should have access the same file at the same time.

A semaphore controls access to a shared resource by using permits in java.

    If permits are greater than zero, then semaphore allow access to shared resource.
    If permits are zero or less than zero, then semaphore does not allow access to shared resource.




