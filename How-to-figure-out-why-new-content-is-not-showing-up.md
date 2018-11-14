### Storyline

Despite new content was successfully to the live site, old data is still shown.

![why old](https://user-images.githubusercontent.com/14172414/48403114-2ea54c00-e768-11e8-8b86-db2c4c04886d.jpg)

Although new data lives in the database, old one is still owns the show - must be cached somewhere around. 

## Caching layers

### HTTP caching 
Browser [caches whatever it is asked to](https://tools.ietf.org/html/rfc7234#section-5.2) (f.e. headers like [Cache-Control](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)).

Request `https://doc.sitecore.net` from [Fiddler composer](https://github.com/mitikov/KeepSitecoreSimple/wiki/When-Fiddler) to see an example:

![sample](https://user-images.githubusercontent.com/14172414/48404166-abd1c080-e76a-11e8-93ec-76e4896234dc.PNG)

Being a part of HTTP protocol definition, the header could be processed by any network device (f.e. proxy).

### CDN caching 

CDN stands for content delivery network and usually acts as a caching layer for media (videos, images)...

No matter how fast your server hard drive is, it still has limited speed. Content delivery network logically is an additional drive with almost infinite speed.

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

Sitecore data units (items) are stored in hierarchical format that can be inspected via following techniques:
* [Sitecore Query](https://community.sitecore.net/technical_blogs/b/sitecorejohn_blog/posts/sitecore-query-cheat-sheet) - gets expensive in terms of CPU as touches all application buisness logic (like access)
* [Fast Query](https://sdn.sitecore.net/upload/sdn5/developer/using%20sitecore%20fast%20query/using%20sitecore%20fast%20query001.pdf) - translated into direct SQL query -> gets slower over time as volume of content grows + becomes a bottleneck in loaded solutions

Content Search API brings following advantages:

 as a data source for renderings drives fast navigation via content hierarchies 