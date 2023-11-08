# What is DotMP?

DotMP is a .NET library for efficient parallel programming. It is heavily inspired by OpenMP, so users familiar with both OpenMP and C# should find most of DotMP to be very familiar. However, there are some key differences which this Wiki aims to outline, as well as providing a tutorial for new users.

# Structure of this Wiki

This wiki is separated into "chapters," with the idea that if you have a background in parallel programming and read the chapters in-order, you should be fluent in DotMP in no time. The chapters are organized as follows:

1. Creating parallel regions and understanding the fork-join paradigm of DotMP
2. Data parallelism with parallel for loops
3. Implementing custom schedulers for parallel for loops.
4. Other miscellaneous but useful constructs you can use within parallel regions
5. Helper methods to let you interface with the DotMP runtime
6. The locking API
7. The atomics API
8. The shared memory API
9. The tasking subsystem and using task-based parallelism