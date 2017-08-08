### What is publishing in Sitecore?

Publishing is the process of moving publishable content from the work-in-progress database to the publishing target.

### When is content publishable?
Item is publishable when **both** points are true:

A) Is either in final workflow state or does not have any workflow assigned:

![not_in_final](https://user-images.githubusercontent.com/14172414/29054837-27bf9a02-7c2b-11e7-80e9-79ebfd3811f3.png)

B) Does not have any publishing restrictions that prevent an item from being published:

![publishing_restrictions](https://user-images.githubusercontent.com/14172414/29055074-d841b3c8-7c2c-11e7-8a30-fb115bdf43b3.png)

## How does it find changes?

Publishing mode is a name for a logic that must find item changes in the whole database. 

There are 3 modes by default.

### Smart mode

Smart mode compares *Revision* field value between the source and target databases. 

![revision](https://user-images.githubusercontent.com/14172414/29053944-9990740e-7c25-11e7-8068-974d1e327440.png)

The field value is changed to a new random guid value whenever an item is changed.

Having different revisions for the same item in different databases indicates an item change.

Drawback: **whole item tree must be enumerated** - meaning all items will sooner or later be loaded (_slow with tons of content_)

### Incremental mode

Incremental mode uses *PublishQueue* table from *source* database. 

Each item modification in *source* database results in a new row being added to *PublishQueue* table:

![publish_queue](https://user-images.githubusercontent.com/14172414/29054137-bbab1ca0-7c26-11e7-89b1-d9f1365d3804.png)

Incremental publish picks only *new* rows (not published previously) for publishing processing.

Once publishing is finished, rows are marked as published to the specific publishing target so that same data is not published twice. 

This is achieved by saving last published row ID to *Properties* table:

![last_published_stamp](https://user-images.githubusercontent.com/14172414/29054300-f52228ec-7c27-11e7-9dc4-cef7d44a3d8f.png)

### Full publish

Publish everything no matter what. Most expensive mode.

## How does publishing work?

Each publishing operation requires a set of steps:

* Ensure vital system items present in publishing target (f.e. languages, templates)
* Figure out the scope of changes
* Ensure caches are up-to-date
* Process each publishing candidate

A set of steps for each publishing candidate:

* Raise publishing-related events
* Check security
* Transform virtual items (clones) to real ones
* Figure out the exact action (publish/skip/remove)
* Add related item to processing
* Update publishing statistics
 
A lot of logic needs to be executed - a suitable place to use pipeline design pattern:

![publishing_pipelines](https://user-images.githubusercontent.com/14172414/29054431-bd2e4384-7c28-11e7-8ebe-b0d3f8e6ebd4.png)

`publish` pipeline shall be used for `Publish` operation in general

`publishItem` pipeline shall be used to process each publishing candidate

## How many publish operations can run at once?

Only **ONE** publish operation is allowed to be executed to the specific target at once to prevent concurrent modifications (spoiling data).

If you see `initializing` message, 99 % there is another publishing being executed, so your one is forced to wait:

![initialize](https://user-images.githubusercontent.com/14172414/29058114-38cf00c4-7c41-11e7-8608-aab6847a4db5.png)

## What about multiple CM servers?

Only **ONE** CM must be configured to perform publish. 

All CM instances must have `Publishing.PublishingInstance` setting pointing to one Sitecore instance.

As a result, publish operation would be executed by the specific instance thanks to Event Queue magic.