## Agenda

Given item is not published for some reason. We want to figure out why!

## Action plan

1. Define which item should be published and why
1. Setup Sitecore to write diagnostic information regarding publishing into logs
1. Trigger publish operation
1. Find matching log entry with explanation why an item was not published

## A bit of theory

Publishing is the process of moving publishable content from the work-in-progress database to the publishing target.

Each publishing operation requires a set of steps:

* Ensure vital system items present in publishing target (f.e. languages, templates)
* Figure out the scope of changes
* Filter only publishable changes
* Figure out related items that should be published together

Then for each publishing candidate, the following must be done:

* Raise publishing-related events
* Check security
* Transform virtual items (clones) to real ones
* Figure out the exact action (publish/skip/remove)
* Update publishing statistics
 
A lot of logic needs to be executed - a suitable place to use pipeline design pattern:
* `publish` pipeline shall be used for `Publish` operation in general
* `publishItem` pipeline is used to process each publishing candidate

### Publishing modes

There are 3 main ways how does Sitecore track item changes:
* Smart mode - compares *Revision* field value between source, and target databases. Since the field is modified whenever an item is changed, the mode can detect changes accurately. 

  The only drawback is **the whole item tree must be enumerated** - meaning all items will sooner or later be loaded -> might be slow on environments with a lot of content

* Incremental mode - uses *PublishQueue* table from *source* database. The table is modified whenever an item is modified in *source* database. 

  Takes all new rows created after previous publish, as last published row ID is stored in *Properties* table.