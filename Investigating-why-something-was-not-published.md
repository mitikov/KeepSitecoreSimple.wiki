## Agenda

An item was not published, however, we expect it to be published!

### Zero step - clarifications

`Item was not published` usually means `changes cannot be seen in the live site`.

An old information might be shown from the HTML cache/indexes/browser cache/CDN, whereas an item could physically exist in `live` site database and it is wrong to blame publishing.

Zero step is to check the existence of an item:

`Select * from Items where id='missing_item_id'`

If nothing is physically stored in the database, it is a time to start the investigation.

### Reasons why an item was not published

1. Item change was not detected by publishing mode
1. Item change was skipped (`publishItem` pipeline responsibility)
1. Publish operation was not executed (Another publishing was executed, and your one is still in a queue)

Sitecore can be configured to write additional information into logs to provide more insights.

### Configuration part

A) Output more publishing-related information by setting **DEBUG** log level:

    <root>
      <priority value="DEBUG"/>
      <appender-ref ref="LogFileAppender"/>
    </root>

    <logger name="Sitecore.Diagnostics.Publishing" additivity="false">
      <level value="DEBUG"/>
      <appender-ref ref="PublishingLogFileAppender"/>
    </logger>

As a result, Debug messages would be printed to logs.

B) Setting 'traceToLog' for UpdateStatistics processor in PublishItem pipeline:

      <processor type="Sitecore.Publishing.Pipelines.PublishItem.UpdateStatistics, Sitecore.Kernel" runIfAborted="true">
        <traceToLog>true</traceToLog>
      </processor>

Sitecore will output reasons for picking specific operation:

> INFO ##Publish Item: Name=__OnSave, Uri=sitecore://master/{62B79128-155C-4210-A4D2-EEC62BB51603}?lang=en&ver=1, Operation=Skipped, ChildAction=Allow, Explanation=The source and target items have the same revision number.

> INFO ##Publish Item: Name=Sample Item, Uri=sitecore://master/{56F6D1D9-DBB1-414F-BF45-E7FC8503EE74}?lang=en&ver=1, Operation=Updated, ChildAction=Allow, Explanation=Version 'en_1' was published.

C) Setting 'high' event timing level

      <events timingLevel="high">

This would force to write time spent for processing each event, and would pinpoint to code slow parts:
> INFO Event ended: item:saved. Elapsed: 42.32

### Trigger publish with configured diagnostics

Once Sitecore is configured, publishing can be triggered to reproduce the issue, and collect diagnostic information.

## Data analysis part

Load resulting Sitecore logs into Log Analyzer, and set string filter to item id:


![no_publishable_version](https://user-images.githubusercontent.com/14172414/29060081-d58e0834-7c4a-11e7-8167-a9cc6f98313b.png)

Item changes were picked by publishing, but the item was considered as unpublishable due to a lack of publishable versions.

### Check publishing restrictions

Let`s locate publishing restrictions for the item via SQL query:

_DECLARE @children TABLE (ID UNIQUEIDENTIFIER PRIMARY KEY (ID))_ --publishing restriction field IDs

_INSERT INTO @children (ID)_

_SELECT ID FROM Items_
 _WHERE ParentID ='{80011BFC-8ECE-4354-BBBE-F4F4F1D2B7CE}' or ParentID = '{BD6DB3D1-78E2-4A9A-A64B-486DB6528B3B}';_ -- Publishing and lifetime section

_WITH PubRestrictions(ItemId, FieldId, [Version],[Language],[Value],[Updated])_
_AS_
_(_
_SELECT v.ItemId, v.FieldId, v.[Version], v.[Language], v.Value, v.Updated FROM VersionedFields v WITH (NOLOCK)_

_WHERE_
_v.FieldId in (select id from @children)_

_and v.value!=''_

_UNION ALL_

_SELECT s.ItemId, s.FieldId,'0', 'shared', s.Value, s.Updated FROM sharedFields s WITH (NOLOCK)_

_WHERE s.FieldId in (SELECT id FROM @children) and s.Value!='')_

_Select TOP (100) PubRestrictions.ItemId, i.Name, f.Name as 'Restriction', PubRestrictions.[Version], PubRestrictions.[Language], PubRestrictions.Value, PubRestrictions.Updated from PubRestrictions_

_JOIN Items i ON i.ID = PubRestrictions.ItemId_
_JOIN Items f ON f.ID = PubRestrictions.FieldId_

_WHERE ItemId = '{C61E96C1-D6B4-400E-A444-D4FF80839217}'_ --The ID of item in question

_ORDER by Updated DESC, [Language] DESC, ItemId_

We get one row:

> C61E96C1-D6B4-400E-A444-D4FF80839217	Am i draft	__Never publish	0	shared	1	2017-08-08 07:09:08.423

Item has *Never publish* check box set that is preventing it from being published.

### Check workflow state for an item

Let`s locate item versions in final workflow via direct SQL query:

_WITH ItemInfo(ItemId,[Version],[Language], WorkflowStateID, Updated)_

_AS (SELECT ItemId, [Version], [Language], Value, Updated AS WorkflowState_

_FROM VersionedFields WITH (NOLOCK) -- do not want to block table_

_WHERE_

_FieldId='{3E431DE1-525E-47A3-B6B0-1CCBEC3A8C98}' -- WorkflowState_

_AND len(value) = 38 -- is set to ID (not empty)_

_AND CONVERT(UniqueIdentifier,value,40)  -- and in final workflow state_

_IN (_

_SELECT ItemId FROM SharedFields WITH (NOLOCK)_

_WHERE_

_[FieldId]='FB8ABC73-7ACF-45A0-898C-D3CCB889C3EE' -- Deployed field_

_and [value]='1') -- is selected_

_)_

_SELECT ItemInfo.ItemId, i.Name , ItemInfo.[Version], ItemInfo.[Language],CONCAT(workflow.Name,'/' ,w.Name) AS 'Workflow info', ItemInfo.Updated as 'Workflow field updated'_

_FROM ItemInfo_

_JOIN Items i ON i.ID = ItemInfo.ItemId_

_JOIN Items w ON w.ID = ItemInfo.WorkflowStateID_

_JOIN items workflow ON workflow.ID = w.ParentID_

_where ItemId='{C61E96C1-D6B4-400E-A444-D4FF80839217}'_

_ORDER BY ItemInfo.Updated DESC_

The query did not output any results - meaning item does not have any items in final workflow.

### Questionable decision

If a publishable item was not published for some reason, it is a time to compare processor list in `publishItem` pipeline with a clean Platform.

If some items are still not published with stock `publishItem`, and `publish` pipelines, it is time to reach Sitecore support.