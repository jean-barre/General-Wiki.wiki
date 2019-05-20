# THREADS

## General

### Processes
A computer with a single CPU, will only run one process at a time.
By running it means that in a specific point in time, the CPU is actively
executing instructions for that process.  
With a single CPU, systems using scheduling can achieve multi-tasking, by which
the time of the processor is time-shared by several processes, permitting each
to advance their computations, seemingly in parallel.  
A process runs for some time and another waiting gets a turn.

The act of reassigning a CPU from one task to another one is called a **context
switch**. When context switches occur frequently enough, the illusion of
parallelism is achieved.

Processes are independent execution units that contain their own state
information, use their own address spaces, and only interact with each other via
inter-process communication (IPC) mechanisms.

A **child process** (also spawn process), is a process that was created by another
process (the parent process), inheriting most of the parent attributes, such as
opened files.  
In UNIX, a child process is in fact created (using **fork**) as a copy of the
parent.  
The child process can then overlay itself with a different program (using
**exec**) as required.  
The very first process, called **init**, is started by the kernel at booting time
and never terminates; other parentless processes may be launched to carry out
various **daemon tasks** in userspace. Another way for a process to end up without
a parent is, if its parent dies leaving an orphan process; but in this case it
will shortly be adopted by init.

### Threads
A thread is a single sequence stream within in a process.
Threads are not independent of one other like processes as a result threads
shares with other threads their code section, data section and OS resources
like open files and signals.  
But, like process, a thread has its own program counter (PC), a register set,
and a stack space.

Threads are popular way to improve application through parallelism.

Threads operate faster than processes due to following reasons:

    - Thread creation is much faster.
    - Context switching between threads is much faster.
    - Threads can be terminated easily
    - Communication between threads is faster.

> Note:
> The Portable Operating System Interface (POSIX) is a family of standards
> specified by the IEEE Computer Society for maintaining compatibility between
> operating systems.  
> POSIX defines the application programming interface (API), along with command
> line shells and utility interfaces, for software compatibility with variants of
> Unix and other operating systems.

## Multithreading in C
Multithreading is not supported by the C language standard. PThread is a POSIX
standard for threads. Its implementation is supported by gcc.

Simple usage:
```c

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>  //Header file for sleep(). man 3 sleep for details.
#include <pthread.h>

// A normal C function that is executed as a thread
// when its name is specified in pthread_create()
void *myThreadFun(void *vargp)
{
    sleep(1);
    printf("Printing GeeksQuiz from Thread \n");
    return NULL;
}

int main()
{
    // pthread_t is an integer used to identify the thread in the system.
    pthread_t thread_id;
    printf("Thread id: %d", thread_id);
    printf("Before Thread\n");
    // fourth argument is used to pass arguments to the function.
    pthread_create(&thread_id, NULL, myThreadFun, NULL);
    // blocks the calling thread, here main, until the thread terminates.
    pthread_join(thread_id, NULL);
    printf("After Thread\n");
    exit(0);
}
```

Compile using:
```shell
$ gcc -lpthread code.c
```

## Multithreading in C++
Multithreading support was introduced in C+11.
Prior to C++11, we had to use POSIX threads or pthreads library in C.

While this library did the job the lack of any standard language provided
feature-set caused serious portability issues. C++ 11 did away with all that and
gave us **std::thread**. The thread classes and related functions are defined in the
thread header file.

Once the object is created a new thread is launched which will execute the code specified in callable.
A callable can be either of the three:

    - a function pointer
    - a function object
    - a lambda expression

After defining callable, pass it to the constructor.

```cpp
#include <iostream>
#include <thread>

void foo(const char* msg)
{
    std::cout << msg << "world" << std::endl;
}

class thread_obj {
    public:
    void operator()(int x)
    {
        for (int i = 0; i < x; i++)
            std::cout << "Thread using function object as  callable"
                << std::endl;
    }
};

int main()
{
    // The callable is a function with arguments.
    std::thread thread_function(foo, "hello");
    // The callable is an object.
    std::thread thread_object(thread_obj(), 3);
    // The callable is a lambda function.
    auto lambda = [](int x) {
        for (int i = 0; i < x; i++)
            std::cout << "Thread using lambda expression as callable"
                << std::endl;
    };
    std::thread thread_lambda(lambda, 3);

    thread_function.join();
    std::cout << std::endl;
    thread_object.join();
    std::cout << std::endl;
    thread_lambda.join();
    return 0;
}
```

Compile using:
```shell
$ g++ -std=c++11 -pthread code.cpp
```

## Protecting Shared Resources
**Mutual exclusion** is the method of serializing access to shared resources.

A **mutex** is a lock that one can virtually attach to some resource.
Once the thread finishes using the shared resource, it unlocks the mutex, which
allows other threads to access the resource.
The code between the lock and unlock calls to the mutex, is referred to as a
**critical section**.  
Different types of mutex:

    - Recursive: allows a thread holding the lock to acquire the same lock again
        which may be necessary for recursive algorithms.
    - Queuing: allows for fairness in lock acquisition by providing FIFO
        ordering to the arrival of lock requests.
    - Reader/Writer: allows for multiple readers to acquire the lock
        simultaneously.
    - Scoped: RAII-style semantics regarding lock acquisition and unlocking.

An important problem associated with mutexes is the possibility of **deadlock**.
A program can deadlock if two (or more) threads have stopped execution or are
spinning permanently.  
A second issue with mutex is **priority inversion**: A higher priority thread
can wait behind a lower priority thread.

Other mecanism for synchronizing threads:
**Join**: collect all relevant threads at a logical synchronization point.  
**Condition variables**: Condition variables allow threads to synchronize to a
value of a shared resource. Used as a notification system between threads.
ex: a counter that once reaching a certain count activate a thread. This thread
would wait on the condition variable while another one notify through a signal.
A broadcast mecanism wakes up multiple thread at a time.  
**Barriers** are functions blocking threads until every single thread calls it.  
**Spinlocks** are locks which spin on mutexes, ie. continuously polling until a
condition has been met.  
**Semaphores** can be binary or counting. Binary one act like simple mutex,
while counting act like recursive mutex:
Many threads can obtain the lock simultaneously until the limit is reached.
This is referred to as **lock depth**.
