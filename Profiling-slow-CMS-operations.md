## Complaining
I have heard a lot of people complaining about slow applications.

Is there a way to find what causes slowness, or our destiny is to to listen to complains all life ? 

How can we track the culprit of the sluggish functioning ?

![slow applications](https://cloud.githubusercontent.com/assets/14172414/15286429/953029b0-1b8f-11e6-941c-f90cdbe31a54.jpg)



## Promise to try
We can give a shot using [dotTrace .NET Performance Profiler](https://www.jetbrains.com/profiler/).


It can record both **local**, and **remote** application ( via service ) code flow, memory allocations, exceptions raised, SQL Queries being executed and so on...

 [3 minutes intro](https://www.jetbrains.com/profiler/documentation/documentation.html) worth to be seen to get a high level overview.


In short - the application can record tons of information, thus it`s **extremely** easy to get lost in the provided data.

![too_much_output](https://cloud.githubusercontent.com/assets/14172414/15286288/bbe7ad9a-1b8e-11e6-8ddc-0c37e5ebdfeb.jpg)

## One step at a time

In order **not** to sink in large volume of information, a simple set of steps must be followed:


1. **Profile session must be as short as possible to avoid capturing other application noise.**

  Chances are high that among dozens of threads running simultaneously, you are only interested in one thread output. 

  Please also take into account that thread would be most likely returned to Threadpool, and get a new task for processing. Thus stopping profile just after slow operation is over is mission-critical.

2. **Profile session must have only one logical operation.**

  They would tell you that everything is slow. But you must be strong **not to panic earlier than needed.** Your goal is to break "everything" word into a set of scenarios (f.e. exact page URL opening, or saving data is slow).

  A good scenario is "_My life is too short to wait for a Workbox to open_", and we`ll have a related demo later.

3. **Same scenario should be profiled a few times**

  Each modern application has caching layers, security providers, database layer. Thus overall performance varies on different factors. We should take a few profiles to get averaged values. 

## Demo: My life is too short to wait for a Workbox to open

### Action plan

Configure dotTrace profiler should be configured as per image (Tracing session and all the other stuff):

![DotTrace_tracing](https://cloud.githubusercontent.com/assets/14172414/15286299/cbeaed42-1b8e-11e6-883b-402e0b26316e.jpg)

***

### NOTES

  * `Start immediately` MUST be UNCHECKED. Otherwise you`ll get tons of useless data that overlaps needed.

  * `Tracing` mode should be picked for correct metrics, rather than random samples.

## Steps to take

1. Prepare slow operation ( Opening Workbox in our demo )

1. Start profiling session

1. Launch slow operation 

1. Wait till operation is completed

1. Stop capturing profile

1. Reproduce aforementioned steps 2-3 times

### Video for more details

Should any question arise, please watch the demo:

[![youtube_Sitecore_dotTrace](https://img.youtube.com/vi/o9vHM89dtf0/0.jpg)](https://www.youtube.com/watch?v=o9vHM89dtf0)

## Analyzing Results

The amount of time spend for slow operation is usually an aggregation of many fast operations, as in our case:

[![NumberOfCalls](https://cloud.githubusercontent.com/assets/14172414/15286300/cbeb250a-1b8e-11e6-83fe-34c85c1052f5.jpg)](https://cloud.githubusercontent.com/assets/14172414/15286300/cbeb250a-1b8e-11e6-83fe-34c85c1052f5.jpg)

A "Workbox" text filter was applied (CTRL+F) to find a needed thread among all.

### What can be done

1. An amount of operations should be reduced, so in our case we can limit number of rows read from database to show in Workbox.
1. Security-related cache should be increased, cache key-indexing can be enabled.
1. Ensure to have low fragmentation levels for SQL Indexes

## Conclusion

DotTrace is a powerful application, but only when used wisely. It will help you to get insights on application internals and will allow you to test performance of different code variations.

It introduces an application overheat, thus be ready to get higher timings during profiling than in real life.