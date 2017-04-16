### What is Race Condition ? Write a program to implement Race Condition and to fix it.

### What is Reentrant Lock. Give an example 

### What is deadlock. Write a program to make deadlock happen. 

Deadlock in java is a part of multithreading. Deadlock can occur in a situation when a thread is waiting for an object lock, that is acquired by another thread and second thread is waiting for an object lock that is acquired by first thread. Since, both threads are waiting for each other to release the lock, the condition is called deadlock.

### How to prevent deadlock. Write a program to prevent deadlock.

To prevent a deadlock to happen. We should not let the thread  be dependent on another other which resource is needed by the current thread.

### "Happens before link" in Java Thread ?

A happens before link exist between all the synchronized or volatile write operations and all synchronized or volatile read operations that follow.

Memory consistency errors occur when different threads have inconsistent views of what should be the same data.
The key to avoiding memory consistency errors is understanding the happens-before relationship. This relationship is simply a guarantee that memory writes by one specific statement are visible to another specific statement. To see this, consider the following example. Suppose a simple int field is defined and initialized:

int counter = 0;
The counter field is shared between two threads, A and B. Suppose thread A increments counter:

counter++;
Then, shortly afterwards, thread B prints out counter:

System.out.println(counter);
If the two statements had been executed in the same thread, it would be safe to assume that the value printed out would be "1". But if the two statements are executed in separate threads, the value printed out might well be "0", because there's no guarantee that thread A's change to counter will be visible to thread B — unless the programmer has established a happens-before relationship between these two statements.

There are several actions that create happens-before relationships. One of them is synchronization, as we will see in the following sections.

1)Each action in a thread happens-before every action in that thread that comes later in the program's order.

2)An unlock (synchronized block or method exit) of a monitor happens-before every subsequent lock (synchronized block or method entry) of that same monitor. And because the happens-before relation is transitive, all actions of a thread prior to unlocking happen-before all actions subsequent to any thread locking that monitor.

3)A write to a volatile field happens-before every subsequent read of that same field. Writes and reads of volatile fields have similar memory consistency effects as entering and exiting monitors, but do not entail mutual exclusion locking.

4)A call to start on a thread happens-before any action in the started thread.

5)All actions in a thread happen-before any other thread successfully returns from a join on that thread.