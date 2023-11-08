One of the most common constructs you will encounter in data-parallel programming is a parallel-for loop. A parallel-for loop takes the contents of a `for` loop and schedules iterations across numerous threads. There are some requirements that **must be met** to ensure that a `for` loop is correctly executed when parallelized in this manner.

1. Each iteration must be **disjoint**. In other words, no iteration can rely on the results of another iteration.
2. Each iteration must be **unordered**. In other words, the `for` loop must be safe to execute iterations in any order.
3. Each iteration must **only write to its own variables**. In other words, if two iterations write to the same result in memory, there is the possibility for race conditions, meaning that a shared variable written to by multiple iterations may be corrupted.

One simple example of a for loop which meets these requirements is called a SAXPY, which stands for "single-precision A times X plus Y." A SAXPY loop looks like this:

```cs
for (int i = 0; i < M; i++)
    y[i] += a * x[i];
```

# Parallel.For

`Parallel.For` is the easiest way to parallelize this loop. Differing from the .NET TPL, you must call `Parallel.For` within a parallel region. Otherwise, you will get an exception. A parallelized SAXPY in DotMP might look like this:

```cs
DotMP.Parallel.ParallelRegion(() =>
{
    DotMP.Parallel.For(0, M, i =>
    {
        y[i] += a * x[i];
    });
});
```

Because a parallel-for is such a common operation, there is a wrapper function that represents the above construct very concisely called `Parallel.ParallelFor`, and looks like this:

```cs
DotMP.Parallel.ParallelFor(0, M, i =>
{
    y[i] += a * x[i];
});
```

`Parallel.ParallelFor` also supports the `num_threads` parameter from `Parallel.ParallelRegion`.

`Parallel.For` supports a couple optional parameters, the two biggest ones being the `schedule` parameter and the `chunk_size` parameter. Both of these go hand-in-hand in **loop scheduling**.

# Loop Scheduling

Loop scheduling is the process by which loop iterations are assigned to threads. Loop scheduling is a problem with lots of research behind it, both from a theoretical perspective and a practical perspective. Loop scheduling may seem easy: just assign each thread an equal fraction of the loop to execute, right? Unfortunately, it's not that simple. There are two main reasons why this approach falls short:

1. Each thread may work through its otherwise equal iterations at a varying pace. This may be because of a heterogeneous processor which has a mix of "fast" and "slow" cores, such as Intel's P/E core architecture or ARM big.LITTLE.
2. Each iteration may require varying amounts of work to complete. This is a special class of loop called an "irregular loop," and optimal scheduling of irregular loops is a proven NP-hard problem.

So what are we to do? Well, DotMP has some approaches which help even out the workload and ensure that parallel-for loops are executed in minimal wall time.

## Static Scheduling

Static scheduling is DotMP's **default scheduler.** If no schedule is passed, or if you pass `DotMP.Schedule.Static` to the `schedule` parameter, static scheduling is used. The static scheduler, in the absence of a `chunk_size` parameter, does the approach listed above. It assigns each thread in the parallel region an equal amount of the for loop to execute.

You can pass a `chunk_size` parameter, which specifies the size of a "chunk." A "chunk" is how much work is executed at a time, and chunks are assigned in round-robin order to threads. For instance, if you have a loop with 64 iterations, 4 threads, and a chunk size of 4, then iterations are assigned as follows:

* Thread 0 gets iterations 0-3, 16-19, 32-35, and 48-51.
* Thread 1 gets iterations 4-7, 20-23, 36-39, and 52-55.
* Thread 2 gets iterations 8-11, 24-27, 40-43, and 56-59.
* Thread 3 gets iterations 12-15, 28-31, 44-47, and 60-63.

We note that static scheduling is often **unoptimal** due to observed behavior with .NET and thread scheduling. Static scheduling, despite being the default, should be used sparsely.

Static scheduling has the **least overhead** of all schedulers. No two threads have to interact at any point during static scheduling, and this can be beneficial for processors where inter-thread communication is expensive. However, as aforementioned, static scheduling in DotMP has been observed to be unoptimal compared to the other schedulers.

## Dynamic Scheduling

Dynamic scheduling is an example of a "load-balancing" scheduler. It does a fairly good job at distributing work evenly among threads, even in the face of highly irregular loops where certain iterations may take many times longer to execute than others. If you pass `DotMP.Schedule.Dynamic` to the `schedule` parameter, dynamic scheduling is used.

Dynamic scheduling keeps a central, shared queue of iterations that threads must request work from. When a thread has no work to do, it fetches a number of iterations from the central queue equal to the `chunk_size` parameter. In the absence of a `chunk_size` parameter, DotMP has a simple heuristic to estimate a good chunk size. However, this is done with no knowledge of the loop and its characteristics, so it may be worth tuning the `chunk_size` parameter to fit your needs.

A small chunk size means that there is greater opportunity for load balancing, e.g., work can be balanced among threads at a higher level of granularity. However, a small chunk size also means more scheduler overhead. A small chunk size is only recommended for loops where each iteration does a great deal of work. A larger chunk size means greatly reduced scheduler overhead, but also means that there's coarser load balancing, and can result in workload imbalance in the worst cases.

## Guided Scheduling

Guided scheduling is another load-balancing scheduler. If you pass `DotMP.Schedule.Guided` to the `schedule` parameter, guided scheduling is used.

Guided scheduling also keeps a central, shared queue of iterations that threads must request work from, in a very similar manner to dynamic scheduling. The difference is how the `chunk_size` parameter is used. Guided scheduling only uses the `chunk_size` parameter as a **minimum** number of iterations to request, but there is no maximum. When a thread requests work from the central queue, it requests a number of iterations **proportional to the number of remaining threads in the queue**. This means that at the beginning of a parallel-for loop, a large number of iterations are requested at a time in order to keep scheduling overhead low. As the number of iterations in the queue drops, a smaller number of iterations are requested at a time to maintain load balancing. The floor is set by `chunk_size`, and by default, is 1.

Guided scheduling is a very versatile scheduler that works great for a large array of loops. Its main weakness is when a for loop has its longest or most expensive iterations at the beginning of the loop (such as an exponential decreasing workload). In cases like this, guided scheduling may run into workload imbalances that it is not able to recover from, in the case that the first chunk requested takes longer to execute than the entire rest of the loop.

## Work-Stealing Scheduling

Work-stealing scheduling is yet another load-balancing scheduler. If you pass `DotMP.Schedule.WorkStealing` to the `schedule` parameter, work-stealing scheduling is used.

Work stealing is, by far, the most complex scheduler in DotMP. At the beginning of execution, each thread in the parallel region gets assigned its own local queue of iterations to execute, identical to how static scheduling works when no chunk size is provided. However, if a thread runs out of work in its queue, it will act as a thief. A thief will randomly select another thread's queue, called the victim, and will "steal" half of that thread's remaining iterations for itself. This continues until all queues are empty.

The `chunk_size` parameter specifies how many iterations a thread executes at a time from its own local queue. It's worth noting that once a thread pulls iterations from the queue and begins executing them, they cannot be stolen by another thread. Like all other schedulers, a higher chunk size means less scheduler overhead, but a low chunk size means finer-grained load balancing.