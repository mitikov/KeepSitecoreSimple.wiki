## Why ?

[Boring CMS documentation](https://sdn.sitecore.net/upload/sitecore6/63/introducing_sitecore_cms_6.3_a4.pdf) states:
> _Event Queues are needed to ensure data and cache coherence and support communication between Sitecore instances._

Hmmm.. Lets put it in a more human language:
> _Whenever you perform a data change (f.e. saving an item) on Sitecore instance, other Sitecore instances must react on that (f.e. remove related cache records, update a local copy of search indexes).  
There must be a mechanism that allows sharing data changes between instances -> **Event Queue**._

### Why not read data directly from database all the times ? 
![](http://i.memeful.com/memes/MaKQDPd/Suspicious-Fry.jpg)

1) Performance  
* **~650** SQL requests are needed to start CMS 7.2 & show a Content Editor with caching enabled ( reading every item only once from database ). 
  * Further attempts to show Content Editor would **not** provoke a single SQL to be executed. 
* **~120 000** SQL requests ( **~ 185 times more** ) to do same without caching.
  * Further attempts to show Content Editor **would provoke** tons of SQL to be executed.  

2) Maintaining search indexes  
* Each instance has own indexes folder which needs to be updated according to data changes when OOB Lucene-based indexes are used.  

Reading data directly from database on every call is too costly, so cannot go further without caching...  
We need to keep track of modifications to update search indexes, thus a sort of storage is needed anyway.

### Why not service, but database ?

1. Indexes are so easy get outdated by missing even a single notification from service ( either network issues, or Sitecore down time )  
2. Service would require connection between Sitecore instances, and would break existing ones ([3.2 Isolating the CM and CD Environments] (https://sdn.sitecore.net/upload/sitecore7/70/scaling_guide_sc70_a4.pdf))

## How does it work?  

Every Sitecore instance would request fresh rows (raised by other instances & stamp higher than last processed) from **EventQueue** table in every content database (f.e. master, core, web) every **2 seconds**.  

The last processed stamp (updated once in 10 seconds) is stored in **Properties** table ( key/value storage ) with _EQStamp_InstanceName_ pattern as a plain number.  

If stamp is NOT found, only 10 minutes-old events would be processed. 

Every read row/event would be de-serialized, and replayed locally as remote one:
* Saving an item locally would result in an **item:saved** event on a local instance, and **item:saved:remote** event to be replayed on other instances
* Whenever a publish operation is ended by publishing instance, a "**publish:end**" event is raised on publishing instance, and "**publish:end : remote**" is to be replayed on another instances
  * This event is used to clean Sitecore HTML caches on Sitecore instances  

### How to subscribe on a particular event?

* Modify a configuration by adding a child 'handler' node with [EventHandler-like signature](https://msdn.microsoft.com/en-us//library/system.eventhandler(v=vs.110).aspx) to 'configuration/sitecore/events' section, like:
<event name="publish:end">
  
        <handler type="Sitecore.Publishing.HtmlCacheClearer, Sitecore.Kernel" method="ClearCache">  

          <sites hint="list">  

            <site>website</site>  

          </sites>  

        </handler>  

      </event>  

* Use Sitecore.Eventing.EventManager.Subscribe<T> API for custom events ( must be serializable )
* Use Sitecore.Events.Event.Subscribe API for known events like "item:saved"


##EventQueue table structure  
     
**EventQueue** table has following columns:  

![](http://2.bp.blogspot.com/-ycoHy8EJiyc/VjneaI2q3oI/AAAAAAAAAFs/ZfJloAiX0KY/s1600/EQView%2BPM.jpg)
* [Id] - not used, will be removed some day  
* [EventType] & **[InstanceType]** - formed as [typeof() and GetType()](http://stackoverflow.com/questions/4537945/what-is-the-difference-of-getting-type-by-using-gettype-and-typeof)  
* **[InstanceData] - Event data in JSON format**  
* [InstanceName] - which instance raised an event  
* [RaiseLocally] & [RaiseGlobally] - bit flags, I`ve never seen RaiseLocally true  
* **[Stamp] - monotonously increasing number to find new rows**  
* **[Created] & [UserName] - nothing to add to the self-descriptive column name**  

## Pitfalls caused by using database  

1. Removing obsolete data from the table can be tricky, as could require a table lock  
2. Keeping a lot of data in each row is painful for MSSQL  
3. Keeping an excessive amount of records in frequently requested table is a bad idea  
4. Using relational database engine for simple operations with non-relational data (that could be done by free database engines) reduces the possibility of [horizontal scaling](https://en.wikipedia.org/wiki/Scalability)

# Potential pitfalls

1. Events could are raised by all threads of all Sitecore instances, whereas processing is done in a single thread. Thus a delay between adding a remote event, and processing could grow during bulk content updates ( f.e. massive publishing ).  
As a result, an obsolete data could stay in caches for a while till removed.
2. An event/row can be removed by cleanup task before processed by all instances, thus Sitecore restart & index rebuild would be needed.  
3. Having too many records in a table could cause cleanup task to fail with timeout, and would keep consuming more and more resources.