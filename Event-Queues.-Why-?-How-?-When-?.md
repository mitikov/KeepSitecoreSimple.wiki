## Why ?

[Boring CMS documentation](https://sdn.sitecore.net/upload/sitecore6/63/introducing_sitecore_cms_6.3_a4.pdf) states:
> _Event Queues are needed to ensure data and cache coherence and support communication between Sitecore instances._

Hmmm.. Lets put it in a more human language:
> _Whenever you perform a data change (f.e. saving an item) on Sitecore instance, other Sitecore instances must react on that (f.e. remove related cache records).  
There must be a mechanism that allows sharing data changes between instances -> a simple/short name - **Event Queue**._

### Why not read data directly from database all the times ? 

1) Performance  
* **~650** SQL requests are needed to start CMS 7.2 & show a Content Editor with caching enabled ( reading every item only once from database ). 
  * Further attempts to show Content Editor would **not** provoke a single SQL to be executed. 
* **120K** SQL select requests ( **~ 185 times more** ) to do same without caching.
  * Further attempts to show Content Editor **would provoke** tons of SQL to be executed.  

2) Maintaining search indexes  
* Each instance has own indexes folder which needs to be updated according to data changes when OOB Lucene-based indexes are used.  

## How ?  

Each Sitecore content database (f.e. master, core, web) has its own **EventQueue** table with following columns:  
* [Id] - not used, we will be removed some day  
* [EventType] & **[InstanceType]** - formed as [typeof() and GetType()](http://stackoverflow.com/questions/4537945/what-is-the-difference-of-getting-type-by-using-gettype-and-typeof)  
* **[InstanceData] - Event data in JSON format**  
* [InstanceName] - who raised an event  
* [RaiseLocally] & [RaiseGlobally] - bit flags, I`ve never seen RaiseLocally true  
* [UserName] - nothing to add to the self-descriptive column name  
* **[Stamp] - monotonously increasing number**  
* **[Created] - nothing to add to the self-descriptive column name**  

Every Sitecore instance would request this table every **2 seconds** attempting to get events raised by other instances with stamp higher than last processed.

### Why table, not service ?

1. Indexes are so easy get outdated by missing even a single notification from service ( either network issues, or Sitecore down time )  
2. Service would require connection between Sitecore instances, and would add extra requirement to a system, and break existing ones ( [3.2 Isolating the CM and CD Environments] (https://sdn.sitecore.net/upload/sitecore7/70/scaling_guide_sc70_a4.pdf) )

### Pitfalls caused by using database  

1. Keeping an excessive amount of records in frequently requested table is a bad idea
2. Keeping a excessive amount of data in a single data row decreasing performance
3. Removing obsolete data from the table can be tricky, as could require a table lock
4. Using relational database engine for simple operations with non-relational data (that could be done by free database engines) reduces the possibility of [horizontal scaling](https://en.wikipedia.org/wiki/Scalability)