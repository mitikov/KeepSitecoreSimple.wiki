### Storyline

Despite new content was successfully published to the live site, old data is still shown.

![why old](https://user-images.githubusercontent.com/14172414/48403114-2ea54c00-e768-11e8-8b86-db2c4c04886d.jpg)

Although new data lives in the database, old one still owns the show - must be cached somewhere around! The article has a few major parts:

1. [Describe caching layers](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-figure-out-why-new-content-is-not-showing-up#caching-layers)
1. [Check which layer stores obsolete content](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-figure-out-why-new-content-is-not-showing-up#checking-which-layer-stores-obsolete-content)
1. [Collect sufficient data set to track the cause](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-figure-out-why-new-content-is-not-showing-up#collecting-diagnostic-data)
1. [Investigating the collected data](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-figure-out-why-new-content-is-not-showing-up#investigation-part)

## Caching layers

Looking at a simplified schema, you should start understanding how funny it is to investigate the causes of some content missing checking Sitecore logs only:

![caching_simplified](https://user-images.githubusercontent.com/14172414/48527997-07659080-e8c8-11e8-9f0a-ffc17cbf03af.png)

### HTTP caching 
Browser [caches whatever it is asked to](https://tools.ietf.org/html/rfc7234#section-5.2) (f.e. headers like [Cache-Control](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)) - request any enterprise-scale site from [Fiddler composer](https://github.com/mitikov/KeepSitecoreSimple/wiki/When-Fiddler) for a good example:

![sample](https://user-images.githubusercontent.com/14172414/48404166-abd1c080-e76a-11e8-93ec-76e4896234dc.PNG)

Being a part of HTTP protocol definition, headers could be understood and cached by any network device (f.e. proxy).

### Content delivery network

Content delivery network (aka CDN) typically acts as a caching layer for media (videos, images)...

No matter how fast your server hard drive is, it still has limited speed; CDN logically is an additional drive with almost infinite speed that acts as cache middleware: 

![CDN_Picture](https://user-images.githubusercontent.com/14172414/48524383-0a0db900-e8bb-11e8-9ffd-453268c47975.jpg)

Since CDN knows nothing about content change, it would keep on serving old content unless explicitly told to refresh cache (through CDN API - call 'clear' handler).

### Kernel-level cache

[Hypertext Transfer Protocol Stack](https://docs.microsoft.com/en-us/iis/get-started/introduction-to-iis/introduction-to-iis-architecture#hypertext-transfer-protocol-stack-httpsys) (aka HTTP.sys driver) provides kernel-level caching:

![request_processing_pipeline](https://user-images.githubusercontent.com/14172414/48455534-8b4f4800-e7f6-11e8-8bec-be90d5379b35.png)

In human readable language - request [may be processed](https://support.microsoft.com/en-us/help/817445/instances-in-which-http-sys-does-not-cache-content) without even reaching your application!

Although the approach improves throughput rate for requests, chances are it might show obsolete content.

### User-mode cache

IIS User-mode caching is designed to [fulfill Kernel-level cache limitations](https://support.microsoft.com/en-us/help/817445/instances-in-which-http-sys-does-not-cache-content) and can be easily configured via UI:

![user-mode-cache](https://user-images.githubusercontent.com/14172414/48456113-cbafc580-e7f8-11e8-96d8-89d3dee5b274.PNG)

And would result in configuration generated:

        <caching>

            <profiles>

                <add extension=".keepSitecoreSimple" policy="CacheForTimePeriod" kernelCachePolicy="DontCache" duration="00:00:30" varyByHeaders="x-header" varyByQueryString="publish" />

            </profiles>

        </caching>

### ASP.NET Output caching

ASP.NET [allows re-using produced markup](https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions-1/controllers-and-routing/improving-performance-with-output-caching-cs) noticeably reducing the performance cost of request processing.

Output caching is vital for highly-loaded applications - exchanges expensive CPU for relatively-cheap RAM.

Needless to say [pure ASP.NET caching engine](https://referencesource.microsoft.com/#System.Web/Cache/OutputCache.cs,45a1067aed6000ee) knows nothing about Sitecore publishing mechanisms, thus would not refresh itself automatically.

### Sitecore HTML caching

[Sitecore analogue of ASP.NET Output HTML caching](https://sitecorebasics.wordpress.com/2011/10/30/basics-of-html-caching/) that gets cleared whenever `publish:end:remote` [event is processed by CD server](https://github.com/mitikov/KeepSitecoreSimple/wiki/Event-Queues.-Why-%3F-How-%3F-When-%3F) for sites defined in HtmlCacheClearer configuration:

<event name="publish:end:remote" >

      <handler type="Sitecore.Publishing.HtmlCacheClearer, Sitecore.Kernel" method="ClearCache">

        <sites hint="list" >

          <site>website</site>

          <site>CustomSite</site>
      </sites>

Whenever Sitecore HtmlCacheClearer runs, it leaves a message in logs: 

> INFO HtmlCacheClearer done.

### Content Search API

Sitecore data units (items) are stored in a hierarchical format that can be inspected via the following techniques:
* [Sitecore Query](https://community.sitecore.net/technical_blogs/b/sitecorejohn_blog/posts/sitecore-query-cheat-sheet) - gets expensive in terms of CPU as touches all application business logic
* [Fast Query](https://sdn.sitecore.net/upload/sdn5/developer/using%20sitecore%20fast%20query/using%20sitecore%20fast%20query001.pdf) - translated into direct SQL query -> gets slower over time as volume of content grows + becomes a bottleneck in loaded solutions

Content Search API brings the following advantages acting as a data source:

* Fast navigation via content hierarchies thanks to each item document knows all parents
* Possibility to configure separate index per logical entity (like news) whitelisting only needed fields

The job to update index is triggered on `publish:end`- at the same time when HTML cache is cleaned. 

While it takes time for a crawling job to finish indexing until that time index has obsolete data.

Should an index-dependant control rely on Sitecore HTML caching, it [must be configured to be cleared on index update](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/search_and_indexing/indexing/indexdependent_html_caching) to tackle time between indexing started and ended:

![indexdependent](https://user-images.githubusercontent.com/14172414/48461162-44b91800-e80d-11e8-9b96-161c865d5e9a.png)

### Sitecore internal caching architecture

Sitecore caching layer is automatically scavenged [whenever data change event is registered in Event Queue](https://github.com/mitikov/KeepSitecoreSimple/wiki/Event-Queues.-Why-%3F-How-%3F-When-%3F).

## Checking which layer stores obsolete content

### Browser and CDN caching

Those could be bypassed by requesting the page from server that hosts an application - opening browser in incognito mode on CD server.

### IIS-level mode

[Failed Request Event Buffering (FREB) is the best way to find out whether or not your request gets cached.](https://docs.microsoft.com/en-us/iis/manage/managing-performance-settings/walkthrough-iis-output-caching#troubleshoot-caching).

Alternatively you can temporary [disable Kernel/User caching layer](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/caching/):

`<system.webServer>`

    <caching enabled="false" enableKernelCache="false" />

`</system.webServer>`

Should caching be the culprit, it would constantly bother you and would be identified during the development stage.

### ASP.NET Output cache

ASP.NET output caching will unlikely be a culprit as Sitecore does not support it - as old data always shown.

Nevertheless, you still could hunt for `OutputCacheAttribute` usages in your project.

### Sitecore caching layer

Sitecore caching layer can be cleaned via `sitecore/admin/cache.aspx` page.

If manual cache scavenge helps, obsolete data was in cache.

### Indexing engine

By default, indexing queries are written into the Search log - one can locate query and replay it via search engine UI (Azure Search Portal/Solr Admin/Luke).

Alternatively, in Content Editor you can navigate to the newly published item in publishing target database (web), and trigger `Re-Index Tree` from `Developer` ribbon (hidden by default -> right click in empty ribbon space to bring it up).

## Collecting diagnostic data 

Game plan:
1. Configure CM to [write whatever was published into the logs](https://github.com/mitikov/KeepSitecoreSimple/wiki/Investigating-why-something-was-not-published)
1. Configure CD to print event processing duration by Sitecore.config change: `<events timingLevel="high">`
1. Modify item -> write down ItemId along with old/new values 
1. Collect [a full memory snapshot of Sitecore](https://kb.sitecore.net/articles/758511) from CD server to act as a base line
1. Prepare but (not start) [dynamic code profiling on CD](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-investigate-slowness-with-PerfView) to record how remote events are being processed by CD
1. Trigger publish from CM and start collection of performance profile on CD
1. Stop dynamic profiling ~30 seconds after publishing is over
1. Collect [a full memory snapshot of Sitecore](https://kb.sitecore.net/articles/758511) from CD server to be compared with 'before'
1. Navigate to the 'faulting' page that shows 'obsolete' content and save its markup to HTML file (will use it to locate cached markup in memory snapshots)
1. Make a screenshot of the page and highlight the area with 'old' content
1. Collect the content of the publishing target 'EventQueue' table -> SELECT * FROM [EventQueue] ORDER BY [Stamp] DESC
1. Grab Sitecore logs + configs generated/used during test from CM and CD

## Investigation part

### Inspect CM logs
Open 'CM' logs and verify item publish event was recorded indeed. It happens item was not published due to some restrictions that are explained in message:

`INFO ##Publish Item: Name=Sample Item, Uri=sitecore://master/{c13d6961-df4a-418a-a20c-60673b356207}?lang=nl-NL&ver=1, Operation=Updated, ChildAction=Allow, Explanation=Version 'nl-NL_1' was published.`

### Find event stamp in EventQueue export

Open EventQueue export and locate `SavedItemRemoteEvent` that matches itemId - write down the stamp, we'll use it later:

![queued_event_parsed](https://user-images.githubusercontent.com/14172414/48468935-49d79080-e828-11e8-89e4-1b895273b61c.PNG)

### Find last processed Event by CD

Sitecore would keep last processed timestamp in memory.

We'll [extract in-memory last processed timestamp](https://github.com/mitikov/MemoryAnalysis/wiki/Intro-to-memory-snapshots-analysis) and compare it with `ItemId` known stamp:

![in_memory_last_timestamp](https://user-images.githubusercontent.com/14172414/48469366-a2f3f400-e829-11e8-9200-11e8b0025938.PNG)

Should in-memory stamp be smaller than our item Event = eventQueue processing lag = [processing speed should be checked via PerfView profile](https://github.com/mitikov/KeepSitecoreSimple/wiki/How-to-investigate-slowness-with-PerfView)

We'll check in-memory stamp is larger scenario = obsolete data left in some caching layer, main - question which one?

### Find a cached match in memory

An old content (markup) is to be located by string match in memory snapshot:

`!strings /m:oldValue`

Followed by `!gcroot` command we'll get an understanding which object owns the data:

![root_for_old_content](https://user-images.githubusercontent.com/14172414/48470022-4560a700-e82b-11e8-9b98-1550b180f5fc.PNG)

[In-memory application code](https://github.com/mitikov/KeepSitecoreSimple/wiki/Loading-application-code-from-Memory-Dump) can be re-generated from snapshot and cache cleanup algorithms questioned.

## BONUS - typical reasons

I'm giving a list of scenarios known to me to show my appreciation of you reading all the article:

1. `EnableEventQueues` setting is `false` in Sitecore configuration = remote events are not replayed = nobody clears in-memory cache.
1. Multiple servers with same `InstanceName` = remote event is marked as processed by instance = another one with the same name will skip it = old data remains in process memory. Leaving non-blank `InstanceName` setting in Azure WebApps with enabled autoscaling = problem.
1. [Multiple worker processes](https://stackoverflow.com/questions/2151251/asp-net-web-garden-how-many-worker-processes-do-i-need) (`Application pool` -> `Advanced Settings` -> `Maximum Worker Processes`) = previous, but trickier to detect. Should you have a single CD and phantom cache problems, I'd suggest double check this point.
1. Last processed timestamp in `Properties` table is set to a crazy high value, thereby causing new events not to be picked - before/after memory snapshot would indicate that; the solution is to remove keys with `_lastProcessed` from Properties table & restart an application.
1. Custom sites not added to the `HtmlCacheClearer` list - just add it.
1. Index-dependent component does not have `clear on index update` set - thus HTML cache gets populated before index update job finishes - just add it.
1. Too many changes (> configured index rebuild threshold) published = full index rebuild + SwitchOnRebuild index used = long delay before indexing ends = expected delay. The solution either disable checkForThreshold on the used index or just wait. Dynamic code profile would show if any computed field consumes much time.
1. Remote events are replayed slower than raised - publishing may take place using multiple threads on the dedicated box, while CD is constantly is under load and processes remote events in a single thread only -> inspecting last processes stamps in after/before memory snapshots would roughly show the number of events per minute processed. Dynamic code profiles would explain the nature of wallclock time consumption. `Caching.CacheKeyIndexingEnabled.*` settings were introduced to improve cache scavenge timings in exchange for additional RAM usage.
1. Custom caching layer used - you'll be able to locate obsolete data in memory snapshots + `gcroot` will highlight your object in the chain.
1. Exceptions in custom handlers preventing further event subscribers from doing their part - dynamic code profile records `Exception` events + exceptions are written to logs.
1. Handler clears cache if a certain field was changed, but never triggers despite field is known to be changed. Sitecore can whitelist field list included into the `SavedItemRemote` event to avoid dull data hammering Event Queue.