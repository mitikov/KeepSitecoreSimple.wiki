### Storyline

Despite new content was successfully to the live site, old data is still shown.

![why old](https://user-images.githubusercontent.com/14172414/48403114-2ea54c00-e768-11e8-8b86-db2c4c04886d.jpg)

Although new data lives in the database, old one is still owns the show - must be cached somewhere around. 

The article has a few major parts:

1. Describe caching layers 
1. Checking which layer stores obsolete content
1. Collect sufficient data set to track the cause

## Caching layers

### HTTP caching 
Browser [caches whatever it is asked to](https://tools.ietf.org/html/rfc7234#section-5.2) (f.e. headers like [Cache-Control](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)).

Requesting `https://doc.sitecore.net` from [Fiddler composer](https://github.com/mitikov/KeepSitecoreSimple/wiki/When-Fiddler) is a good example:

![sample](https://user-images.githubusercontent.com/14172414/48404166-abd1c080-e76a-11e8-93ec-76e4896234dc.PNG)

Being a part of HTTP protocol definition, the header could be understood and cached by any network device (f.e. proxy).

### CDN caching 

CDN stands for content delivery network and usually acts as a caching layer for media (videos, images)...

No matter how fast your server hard drive is, it still has limited speed. Content delivery network logically is an additional drive with almost infinite speed: 

![CDN_Picture](https://user-images.githubusercontent.com/14172414/48524383-0a0db900-e8bb-11e8-9ffd-453268c47975.jpg)

Since CDN knows nothing about content change, it would keep on serving old content.

The typical solution is to tell CDN data was changed (through CDN API, usually call certain handler).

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

Should a dependant control utilize Sitecore HTML caching, it [must be configured to be cleared on index update](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/search_and_indexing/indexing/indexdependent_html_caching) so that fresh markup is cached:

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

### ASP.NET Output cache

ASP.NET output caching will unlikely be culprit as Sitecore does not support it - as old data still shown.

Nevertheless, you still could hunt for `OutputCacheAttribute` usages in your project.

### Sitecore caching layer

Sitecore caching layer can be cleaned via `sitecore/admin/cache.aspx` page.

If manual cache scavenge helps, obsolete data left in cache.

### Indexing engine

By default, indexing queries are written into the Search log - one can locate query and replay it via search engine UI (Azure Search Portal/Solr Admin/Luke)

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
1. Navigate to the 'faulting' page that shows 'obsolete' content and save its markup to HTML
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

We'll take a look at cases when in-memory stamp is larger, meaning obsolete data left in some caching layer.

### Find match in memory

An old content (markup) is to be located by string match in memory snapshot:

`!strings /m:oldValue`

Followed by `!gcroot` command we'll get an understanding which object owns the data:

![root_for_old_content](https://user-images.githubusercontent.com/14172414/48470022-4560a700-e82b-11e8-9b98-1550b180f5fc.PNG)

[Application code](https://github.com/mitikov/KeepSitecoreSimple/wiki/Loading-application-code-from-Memory-Dump) can be re-generated from memory snapshot and cache cleanup algorigthms questioned.