## Complaining
I have heard a lot of people complaining about slow applications.
Is there a way to find what causes slowness, or our destiny is to to listen to complains all life ?
How can we track the culprit of the sluggish functioning ?

## Promise
We can give a shot using [dotTrace .NET Performance Profiler](https://www.jetbrains.com/profiler/).


It can record both **local**, and **remote** application ( via service ) code flow, memory allocations, exceptions raised, SQL Queries being executed and so on...

 [3 minutes intro](https://www.jetbrains.com/profiler/documentation/documentation.html) worth to be seen to get a high level overview.


In short - the application can record tons of information, thus it`s **extremely** easy to get lost in the provided data.


In order **not** to sink in large volume of information, a simple set of steps must be followed:
1. A short 