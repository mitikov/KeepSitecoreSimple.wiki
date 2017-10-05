### Why relying on HTML cache?
You will not print an exactly same family photo whenever you want to see it, right? 

Why do you force an application to do so by rendering exactly same markup for each request? 

HTML cache allows reusing already produced markup for renderings thereby much speeding up request processing in high loaded solutions.

### Find all cacheable renderings

Sitecore presentation concept is based on `renderings` that can set default `caching` configuration:

![html_caching](https://user-images.githubusercontent.com/14172414/31218376-b3ff5c5c-a9ec-11e7-92f8-4f5054245530.png)

Knowing that every shared field value is stored in `SharedFields` table, we can easily find the list of renderings that have caching configured:

`SELECT [RenderingItem].ID as 'RenderingID', [RenderingItem].Name as 'RenderingName', [FieldDefinition].Name as 'Field', `

`CASE `

`WHEN ([Field].Value)='1' THEN 'Yes' ELSE 'No'`

`END AS [Enabled]`

`FROM [SharedFields] [Field]`

`JOIN Items [RenderingItem] ON [Field].ItemId = [RenderingItem].ID`

`JOIN Items [FieldDefinition] ON [Field].FieldId = [FieldDefinition].ID`

`WHERE [Field].FieldId in (SELECT ID FROM Items WHERE ParentID='64CA39AE-89D3-4A78-B1F9-9E907CAAE6BC')`

`AND [Field].[Value]='1'`

`ORDER BY RenderingID`

## Inspecting Standard Values

Default presentation is be assigned to `Standard Values`, thus it can also enforce cacheable settings:

![standard_values](https://user-images.githubusercontent.com/14172414/31219172-12c78b36-a9ef-11e7-9bb0-216b63ac1a30.png)

Knowing that:
* Layout is a shared field
* Layout has XML format

[SQL query](https://github.com/mitikov/KeepSitecoreSimple/files/1358928/Cacheable_standard_values.sql.txt) can be composed to get a list of standard values with predefined cacheable presentation:

![cacheable_standard_values](https://user-images.githubusercontent.com/14172414/31222546-0a24e608-a9fa-11e7-98f1-915b2e049656.png)


