## What is `Index update strategy`?

Sitecore has an [Information retrieval engine](https://en.wikipedia.org/wiki/Information_retrieval) OOB. It uses [indexes](https://en.wikipedia.org/wiki/Search_engine_indexing#Indexing) to perform information retrieval faster.

We must decide on how do we want update information in Sitecore Content indexes, so `the steps must be taken in order to populate index with fresh data` can be names as `index update strategy`.

John has written a good post describing [INDEX UPDATE STRATEGIES](http://www.sitecore.net/learn/blogs/technical-blogs/john-west-sitecore-blog/posts/2013/04/sitecore-7-index-update-strategies.aspx) that is worth reading to get a high level overview.

## How does `OnPublishEnd` strategy work?

It will subscribe to PublishEnd event (both local and remote) during Initialization, and will produce _'Initializing OnPublishEndAsynchronousStrategy.'_ message in Sitecore Crawling logs.

As soon as PublishEnd event is raised, it will read new (larger stamp than last `index.Summary.LastUpdatedTimestamp` already processed) events from Event Queue, and produce a job to update index

![EventQueue Processing](https://cloud.githubusercontent.com/assets/14172414/15852034/45de1b3e-2cd2-11e6-97c9-8b99ff0b70d7.jpg)


### Where is last processed row number stored?

The last processes stamp is stored in `core->properties` table **by default**, however it is [not recommended in high-loaded solutions](https://kb.sitecore.net/articles/930920)

It is better to store that index metadata on the file system (data\indexes\properties\) as per solution in aforementioned article, which is included into [CMS 7.2 U5 ref. 417664](https://sdn.sitecore.net/products/sitecore%20v5/sitecore%20cms%207/releasenotes/changelog.aspx)

### How can I check that strategy updates index ?

* The difference between `index.Summary.LastUpdatedTimestamp` and latest event in Event Queue (`database.RemoteEvents.Queue.GetLastEvent()`) is way **toooo** big, and there is no massive publish operation going on

* There are no running/queued index update jobs reported by [Jobs Viewer, part of CMS Administration component](https://marketplace.sitecore.net/Modules/ExperienceContentManagementAdministration.aspx)