### Agenda

Despite [Moore's law](https://en.wikipedia.org/wiki/Moore%27s_law) & [50 years ago a computer](https://en.wikipedia.org/wiki/Apollo_Guidance_Computer) was capable of bringing man to the moon, we still observe slowness in certain scenarios - like application start.

![moon](https://user-images.githubusercontent.com/14172414/39614367-e690deec-4fa1-11e8-9cb4-ca88375ab4b2.jpg)

Actions to take:

* Cry & suffer - most popular route
* Fight

If you pick fighting as I do, the question is - whom to fight with?

Do you wanna [fight windmills](https://en.wikipedia.org/wiki/Don_Quixote) or tackle an actual problem?

If you are interested in end results rather than investigation flow, just [click here](https://github.com/mitikov/KeepSitecoreSimple/wiki/Steps-to-improve-performance).

### Step uno - know your enemy

> If you know the enemy and know yourself, you need not fear the result of a hundred battles.

>  If you know yourself but not the enemy, for every victory gained you will also suffer a defeat. 

> If you know neither the enemy nor yourself, you will succumb in every battle.

Only after knowing the nature of the slowness accurate steps can be done.

Nature can be acknowledged by observing - [dynamic profiling](https://channel9.msdn.com/Series/PerfView-Tutorial/PerfView-Tutorial-11-Data-Collection-for-Server-Scenarios) is the approach we'll take here.

### Collection Part

Run PerfView with default values and pick 'Thread Time' for collection:

![perf_view_base_collection](https://user-images.githubusercontent.com/14172414/39616197-d4a72a64-4fac-11e8-9403-2ceca7ba4c92.PNG)

**NOTE**: Similar approach can be taken in [KUDU for Azure Web Apps](https://azure.microsoft.com/en-us/blog/remote-profiling-support-in-azure-app-service/).

Request page in the browser and wait for it to be loaded = congrats you have some data to check.

## Analysis Part (fun is here)

I've recorded the 9.0u1 startup.

The first step is to verify needed process is there -> open `process summary` report:

![https://user-images.githubusercontent.com/14172414/39616596-d6217abe-4fae-11e8-9a5e-0ea485a45b9f.png](https://user-images.githubusercontent.com/14172414/39616596-d6217abe-4fae-11e8-9a5e-0ea485a45b9f.png)

The second step is to see what are threads doing during in the trace -> navigate to `advanced` -> `thread time`.

`CPU` **VS** `Blocked` time indicates tons of blocking takes place: 

![block_vs_CPU](https://user-images.githubusercontent.com/14172414/39669826-c17ad462-5129-11e8-8928-f6c0a1a94514.png)

Let's do `a right click` on `blocked` -> `include item` -> switch to `Flame Graph` view  to inspect code affected from blockings.

Despite blocking is expected for certain threads (f.e. thread pool threads, filewatchers, heartbeat), they appear on our view. 

Let's filter them out by top right input **ExcPats**: `FileWatcher;semaphore;heartbeat;scheduler`

The next step is to watch only Sitecore-logic by adding `Sitecore` filter for **IncPats**

The last step is to set the **Fold%** = to fish only for big haul: