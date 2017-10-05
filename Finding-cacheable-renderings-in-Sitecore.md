### Why relying on HTML cache?
You will not print an exactly same family photo whenever you want to see it, right? 

Why do you force an application to do so by rendering exactly same markup for each request? 

HTML cache allows reusing already produced markup for renderings thereby much speeding up request processing in high loaded solutions.

### Find all cacheable renderings

Sitecore presentation concept is based on `renderings` that can set default `caching` configuration:

![html_caching](https://user-images.githubusercontent.com/14172414/31218376-b3ff5c5c-a9ec-11e7-92f8-4f5054245530.png)

Knowing that every shared field value is stored in `SharedFields` table, we can [easily find the list of renderings that have caching configured](https://github.com/mitikov/KeepSitecoreSimple/files/1359059/find_cacheable_renderings.sql.txt).

## Inspecting Standard Values

Default presentation is be assigned to `Standard Values`, thus it can also enforce cacheable settings:

![standard_values](https://user-images.githubusercontent.com/14172414/31219172-12c78b36-a9ef-11e7-9bb0-216b63ac1a30.png)

Knowing that:
* Layout is a shared field
* Layout has XML format

[SQL query](https://github.com/mitikov/KeepSitecoreSimple/files/1358928/Cacheable_standard_values.sql.txt) can be composed to get a list of standard values with predefined cacheable presentation:

![cacheable_standard_values](https://user-images.githubusercontent.com/14172414/31222546-0a24e608-a9fa-11e7-98f1-915b2e049656.png)

## Inspecting layout field for items

One directly can assign/modify presentation on items. Knowing that:
* Items do not store the whole `layout` information, but only `delta`
* Latest Sitecore allows storing different presentation for different versions (so-called [Final layout](http://www.verndale.com/insights/blog/2017/february/what-you-need-to-know-about-sitecore-shared/))

We can compose [one more SQL query](https://github.com/mitikov/KeepSitecoreSimple/files/1359057/inspect_layout.sql.txt).

## Conclusions

Re-using rendered markup is crucial for getting high throughput. 

Even though Sitecore offers a powerful HTML caching mechanism, people start using it only after stepping into performance issues and high response rates.