## Why ?

[Boring CMS documentation](https://sdn.sitecore.net/upload/sitecore6/63/introducing_sitecore_cms_6.3_a4.pdf) states:
> _Event Queues are needed to ensure data and cache coherence and support communication between Sitecore instances._

Hmmm.. Lets put it in a more human language:
> _Whenever you perform a data change (f.e. saving an item) on Sitecore instance, other Sitecore instances must react on that (f.e. remove related cache records).  
There must be a mechanism that allows sharing data changes between instances.  
A simple/short name - **Event Queue**._

### Why not read data directly from database all the times ? 

1) Performance  
* **~650** SQL requests are needed to start CMS 7.2 & show a Content Editor with caching enabled ( reading every item only once from database ). 
  * Further attempts to draw Content Editor would **not** provoke a single SQL to be executed. 
* **120K** SQL select requests ( **~ 185 times more** ) to do same without caching.
  * Further attempts to draw Content Editor would provoke tons of SQL to be executed.  

2) Maintaining search indexes  
* Each instance has own indexes folder which needs to be updated according to data changes when OOB Lucene-based indexes are used.  

## How ?