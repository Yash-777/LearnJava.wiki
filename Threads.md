#### Threads - Multi Threading
 * How to interrupt a running Threads
 * Synchronized block. in multi thread concept how do other threads.
 * How do we come to know the block is used by other thread so we need to wait.
> Multi Threading over shared resource can be achieved in two ways internal-synchronized member and lock variable.
>  * [Java ReentrantLock - fairness, tryLock and more](https://www.youtube.com/watch?v=ahBC69_iyk4)

---
	
> Object level lock vs Class level lock in Java.

In Java, a synchronized block of code can only be executed by one thread at a time. Also, java supports multiple threads to be executed concurrently. This may cause two or more threads to access the same fields or objects at same time.