## Agenda

The article shows how to get an understanding how time is spent between methods in a given scenario.

We'll try to understand the nature of the Experience Editor opening speed and potential steps to improve it.

The game plan is:
* Record the video showing what are threads doing
* Find the `slow` operation in the video by filtering other participants
* Figure out what makes it slow

### Step uno - configure profiling

We'll use the free [PerfView](https://github.com/Microsoft/perfview/blob/master/documentation/Downloading.md) by [Microsoft](https://channel9.msdn.com/Shows/Defrag-Tools/Defrag-Tools-113-PerfView-Part-1) - just 2 clicks to collect the needed data:

<img width="284" alt="perfview-collect" src="https://user-images.githubusercontent.com/14172414/41093553-36e6b190-6a7e-11e8-80e7-7c6c606765cb.png">

Important to select **ALL CHECKBOXES** as `Thread Time` is unchecked by default:

<img width="648" alt="perfview_2018-06-07_17-54-47" src="https://user-images.githubusercontent.com/14172414/41093269-79780604-6a7d-11e8-8a34-58119cd0b101.png">

Once you push `Start Collection` data needed in 98% cases is already picked.

### Step dos - prepare the operation

1. The closer profiling session matches the `slow` operation timing, the less noise you get 
1. A few 2 long profiles are far better than one hour long

![the faster you stop](https://user-images.githubusercontent.com/14172414/41147909-30495948-6b3a-11e8-9541-6089a7e507ac.jpg)

Please do **NOT** collect profiles longer than a few minutes.

The demo is to investigate what affects Experience Editor opening performance, preparation = login to Sitecore.

### Collection time

Main points from [How to collect performance profiles for slow pages by PerfView](https://www.youtube.com/watch?v=vKZFEpy8sJ0):

1. Start the collection
1. Perform slow operation (Request Experience Editor page)
1. Stop collection after page fully loaded

### Analysis time

![less_than_2_min](https://user-images.githubusercontent.com/14172414/41148237-0f975410-6b3b-11e8-81f4-f78ab41ef619.jpg)

The definitive description of the steps from [How to analyze the PerfView profile with thread time](https://www.youtube.com/watch?v=lJnpT2bq7HA) data video:

* Advanced group already ships with a cooked report `Thread Time (with Tasks) Stacks` - just open it
* Add the values to the `IncPats` textbox to filter out tons of non-needed data:
  * `Sitecore` to only include frames having smth to do with our application
  * `System.Web` to only include frames dealing with Web operations (filter out FileWatchers and background workers)
* Find the heaviest thread by ordering frames `Inc` column and adding it to `IncPats` filter
* Hiding the noise done by fast operations by setting `Folding` to a few %
* There are well-known empty methods that do not cause any load and can be `Folded` to simplify the graph, examples:
  * CorePipeline.Run -> just invoke processors one-by-one
  * dynamicClass -> Sitecore Reflection feature allowing fastest method call
* Switching to the `Flame graph` view we can hover over bars to find what slows us down
  * The wider bar - the more time spent there
  * Colors do not matter, they were picked to easily distinguish different frames

Our example shows `System.Web.Compilation.BuildManager.GetCompiledType` consumes a big pile of time.

### What is next?

* Review the [source code](https://referencesource.microsoft.com/#System.Web/Compilation/BuildManager.cs,716e7339c13ede56) for any obvious reason
* [Debug the code with runtime values](https://github.com/mitikov/KeepSitecoreSimple/wiki/Debugging-framework-internals-without-source-code) to see what is so specific here 
* Create a [micro-benchmark](https://github.com/dotnet/BenchmarkDotNet) with current code **VS** suggested measuring the performance gain/win

![perfview_summary](https://user-images.githubusercontent.com/14172414/41148463-a169906a-6b3b-11e8-9dfd-c7f0925c65ac.jpg)
