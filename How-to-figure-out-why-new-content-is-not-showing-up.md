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

Since CDN knows nothing about content change, it would keep on serving old content.

The typical solution in this case is to tell CDN data was changed (through)